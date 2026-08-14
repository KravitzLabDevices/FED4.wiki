| | FED3 | FED4 |
|---|---|---|
| **Processor** | SAMD21 M0  | ESP32-S3|
| **Nose-pokes** | Two IR beam-break (Left, Right) | Three touch sensing (Left, Center, Right) |
| **Pellet dispenser** | Legacy mechanism | Improved "cement mixer" mechanism |
| **Pellet monitoring** | Beam-break | Beam-bream |
| **Mouse presence at pellet well** | None | ToF proximity sensing |
| **Environmental monitoring** | None| Temp, Humidity, Light, Barometric, VOCs |
| **Activity monitoring** | None| Presence and motion via passive IR sensing |
| **Other sensors** | None| Magnetic fields, accelerometer |
| **Wireless connectivity** | None | WIFI and BLE onboard, requires cloud service |
| **Audio** | Simple beeper | 16 bit audio, 1W speaker |
| **Haptic vibration** | None | Haptic motor |
| **Screen** | Sharp Memory Display 144×168, side-mounted | Kyocera display 400x240, 2x size, back mounted |
| **User buttons** | None | Three |
| **Input/Output lines** | One | Three |
| **Logging resolution** | Seconds | Milli-seconds |
| **Battery** | 3.7V 4400 mAh provides ~1 week of normal use | 3.7V 4400 mAh provides ~1 week of normal use |
| **Pellets** | 20 mg precision pellets (TestDiet, Bio-Serv, etc.) | 20 mg precision pellets (TestDiet, Bio-Serv, etc.) 
| **Dimensions** | 135W × 85D × 86H (mm)  | 125W × 100D × 110H (mm) |
| **Expansion ports** | 1 I2C inside | 2 I2C inside, one 3V switchable line|
---

## Chipsets used in FED4
| Subsystem | Chip | Notes |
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
| Display | **Kyocera Memory Display** | 400x240, SPI, 1-bit monochrome |
| Wireless | **ESP32-S3** | WIFI and BLE | 