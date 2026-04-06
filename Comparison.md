# FED4 vs FED3 (Quick Comparison)

This page summarizes high‑level differences using the **FED4 README** and the **FED3 specifications/wiki**. Where FED4 specs are not published, the table notes “not listed.”

| Category | FED4 | FED3 |
|---|---|---|
| **Nose‑pokes** | Three cap-touch (Left, Center, Right) | Two beam-break (Left, Right) |
| **Pellet dispenser** | Improved "cement mixer" dispenser mechanism | Legacy FED3 dispenser mechanism |
| **Pellet monitoring** | Beam-bream and ToF sensor for mouse presence | Beam-break |
| **Environmental monitoring** | Temp, Humidity, Light, Barometric, VOCs | None|
| **Activity monitoring** | Presence and motion via passive IR sensing | None|
| **Other sensors** | Magnetic fields, accelerometer | None|
| **Wireless connectivity** | WIFI and BLE onboard, requires cloud service | None |
| **Audio** | 16 bit audio | Simple beeper |
| **Haptic vibration** | Yes | No |
| **Screen** | Sharp Memory Display 144×168, back mounted | Sharp Memory Display 144×168, side-mounted |
| **User buttons** | Three | None |
| **Input/Output lines** | Three | One |
| **Logging resolution** | Milli-seconds | Seconds |
| **Battery** | 3.7V 4400 mAh provides ~1 week of normal use | 3.7V 4400 mAh provides ~1 week of normal use |
| **Pellets** | 20 mg precision pellets (TestDiet, Bio‑Serv, etc.) | 20 mg precision pellets (TestDiet, Bio‑Serv, etc.) 
| **Dimensions** | 125W × 100D × 110H (mm)  | 135W × 85D × 86H (mm) |
| **Processor** | ESP32-S3| SAMD21 M0  |

---

## Specific chipsets used in FED4
| Subsystem | Chip / module | Notes |
|---|---|---|
| Main platform | **ESP32‑S3** ||
| Power / battery | **MAX17048** | LiPo fuel gauge / battery monitor |
| Timekeeping | **DS3231** | Precision Real-time clock (RTC) |
| Environmental sensing | **BME680** | Temperature / humidity / pressure / gas |
| Environmental sensing | **VEML7700** | Ambient light |
| Motion | **STHS34PF80** | IR Motion and presence sensor |
| Proximity to pellet | **VL53L1X** | Time-of-flight (ToF) distance / proximity |
| Inertial | **LIS3DH** | 3-axis accelerometer |
| Magnetic | **MLX90393** | 3-axis magnetometer  |
| Audio | **MAX98357A** | I2S audio amplifier |
| LEDs | **NeoPixel / WS2812-family** | RGB LEDs (front strip + status pixel) |
| I/O expansion | **MCP23X17** (MCP23017 family) | GPIO expander |
| Display | **Sharp Memory Display** | 144×168, SPI, 1-bit monochrome |
| Wireless | ESP32-S3 | **WIFI and BLE** | 