# Shrike-Fi BLE to ForgeFPGA LED Controller

Control the on-board LED of a **Renesas SLG47910 ForgeFPGA** wirelessly over **Bluetooth Low Energy (BLE)** using an **ESP32-S3** (ESP-IDF + NimBLE). The ESP32-S3 flashes the embedded FPGA bitstream over SPI at boot, advertises a BLE GATT server, and forwards incoming ASCII commands (`'1'` / `'0'`) over UART to a synthesizable Verilog UART receiver running on the ForgeFPGA.

---

## System Architecture

```text
[Phone: nRF Connect]
        │  BLE GATT Write (Service 0xFFE0 / Char 0xFFE1)
        ▼  ASCII '1' (ON) or '0' (OFF)
[ESP32-S3 (ESP-IDF + NimBLE)]
   ├── SPI2 (Boot-time) ──► Flashes FPGA_bitstream_MCU.bin (46,408 bytes)
   ├── GPIO21           ──► Mirrors LED state on ESP32-S3 onboard LED
   └── UART1 TX (GPIO17) ──► 9600 baud, 8N1
        │
        ▼
[Renesas SLG47910 ForgeFPGA]
   ├── 50 MHz OSC_CLK   ──► 2-FF Synchronizer + UART RX FSM (5208 clks/bit)
   └── GPIO16_OUT       ──► Toggles FPGA On-board LED
```

---

## Hardware & Pin Mapping

### ESP32-S3 to ForgeFPGA (SPI Bitstream Flashing)
| Signal | ESP32-S3 Pin | Notes |
| :--- | :--- | :--- |
| `FPGA_SPI_MOSI` | `GPIO_NUM_11` | SPI2 MOSI |
| `FPGA_SPI_MISO` | `GPIO_NUM_13` | SPI2 MISO |
| `FPGA_SPI_SCLK` | `GPIO_NUM_12` | SPI2 Clock (1 MHz, Mode 0) |
| `FPGA_SPI_CS` | `GPIO_NUM_10` | Manual CS control during streaming |
| `FPGA_EN_PIN` | `GPIO_NUM_14` | FPGA Reset / Enable |
| `ESP_LED_PIN` | `GPIO_NUM_21` | ESP32-S3 onboard status LED |

### ESP32-S3 to ForgeFPGA (UART Control Bridge)
| Signal | ESP32-S3 Pin | ForgeFPGA Signal | Settings |
| :--- | :--- | :--- | :--- |
| UART1 TX | `GPIO_NUM_17` | `esp_uart_rx` (`GPIOx_IN`) | 9600 baud, 8N1 |
| UART1 RX | `GPIO_NUM_18` | *(Optional)* | Reserved for future TX reply |
| GND | `GND` | `GND` | Common ground required |

---

## Prerequisites

* **ESP-IDF** (tested on `v5.5.4`, target `esp32s3`)
* **Renesas Go Configure Software Hub** (ForgeFPGA `SLG47910`)
* **nRF Connect for Mobile** or **Serial Bluetooth Terminal** (BLE mode) on Android/iOS

---

## 1. ForgeFPGA Bitstream Setup

1. Open **Go Configure Software Hub** and create a new **SLG47910** ForgeFPGA project.
2. Paste the Verilog UART receiver (`esp32_led_control`) into `main.v` and click **Synthesis**.
   * Runs on the internal **50 MHz** oscillator (`50,000,000 / 9600 = 5208` cycles/bit).
   * Uses a 2-flip-flop synchronizer on `esp_uart_rx` to prevent metastability.
   * Sets `LED = 1` on ASCII `'1'` (`8'h31`) and `LED = 0` on ASCII `'0'` (`8'h30`).
3. Open the **IO Planner** and map the signals:
   * `clk` → `OSC_CLK`
   * `clk_en` → `OSC_EN`
   * `LED` → `GPIO16_OUT`
   * `LED_en` → `GPIO16_OE`
   * `esp_uart_rx` → `GPIOx_IN` (wired to ESP32-S3 `GPIO_NUM_17`)
4. Save the IO Planner and click **Generate Bitstream**.
5. Copy `ffpga/build/bitstream/FPGA_bitstream_MCU.bin` into your ESP-IDF project's `main/` directory.

---

## 2. ESP-IDF Firmware Configuration

### Enable NimBLE in `menuconfig`
Run `idf.py menuconfig` and configure:
* **Component config → Bluetooth → `[*] Bluetooth`**
* **Component config → Bluetooth → Host → `(X) NimBLE - BLE only`**

*(Alternatively, add the following to `sdkconfig.defaults` and run `idf.py reconfigure`:)*
```ini
CONFIG_BT_ENABLED=y
CONFIG_BT_NIMBLE_ENABLED=y
```

### Update `main/CMakeLists.txt`
Ensure `bt` is listed in `REQUIRES` and the FPGA bitstream is embedded:
```cmake
idf_component_register(
    SRCS "main.cpp"
    INCLUDE_DIRS "."
    REQUIRES driver nvs_flash bt
    EMBED_FILES "FPGA_bitstream_MCU.bin"
)
```

---

## 3. Build, Flash, and Monitor

```bash
idf.py set-target esp32s3
idf.py build
idf.py -p COM17 flash monitor
```

### Expected Boot Log
```text
I (1340) SHRIKE_FI: STARTING SHRIKE-FI BLE -> FPGA CONTROLLER
I (1340) SHRIKE_FI: FPGA SPI interface initialized
I (1340) SHRIKE_FI: Flashing 46408 bytes to FPGA...
I (1780) SHRIKE_FI: FPGA flashing complete
I (1780) SHRIKE_FI: FPGA UART initialized on TX=17
I (1880) SHRIKE_FI: BLE advertising as "Shrike-FPGA-LED"
```

---

## 4. Testing with nRF Connect

1. Open **nRF Connect** and scan for **`Shrike-FPGA-LED`**.
2. Tap **CONNECT**.
3. Expand **Unknown Service (`0xFFE0`)** → **Unknown Characteristic (`0xFFE1`)**.
4. Tap the **Write (up-arrow)** icon, switch the input format to **TEXT (UTF-8)**:
   * Send **`1`** → Both the ESP32-S3 LED (`GPIO21`) and ForgeFPGA LED (`GPIO16`) turn **ON**.
   * Send **`0`** → Both LEDs turn **OFF**.
5. Confirm `I (...) SHRIKE_FI: Sent '1' to FPGA` appears in the serial monitor.

---

## Troubleshooting

### `fatal error: nimble/nimble_port.h: No such file or directory`
* Verify **NimBLE** is enabled in `idf.py menuconfig` under **Component config → Bluetooth**.
* Verify `bt` is included in `REQUIRES` inside `main/CMakeLists.txt`.

### nRF Connect shows an old/wrong UUID instead of `0xFFE0`
Android caches GATT services by MAC address when a device was previously bonded.
1. Disconnect in nRF Connect.
2. Go to **Android Settings → Bluetooth**, find **`Shrike-FPGA-LED`**, and tap **Forget / Unpair**.
3. Toggle phone Bluetooth **OFF** and **ON**, restart nRF Connect, and reconnect.
4. Tap the top-right **`⋮`** menu → **Refresh device cache**.

### No serial log when writing to `0xFFE1`
Make sure you are sending **TEXT (UTF-8)** `'1'` (`0x31`) or `'0'` (`0x30`), not raw hex `0x01` / `0x00`.

---

## Future Enhancements

* **Hardware PWM Dimming:** Send brightness values (`0–255`) over BLE to drive an 8-bit PWM counter on the ForgeFPGA.
* **Bidirectional BLE Notifications:** Add a UART TX module in Verilog to report FPGA status or button presses back to the phone.
* **SPI Register Control:** Reuse the existing SPI bus post-configuration to read/write FPGA registers without a separate UART wire.
