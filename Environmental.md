# FED4 Environmental Sensing: Temperature, Light, Humidity & Gas

The FED4 monitors **temperature**, **humidity**, **pressure**, **gas** (air quality), and **ambient light** via two integrated sensors. Values are polled at startup and periodically (e.g. every 10 minutes), stored in member variables, logged to SD, and shown on the display where applicable.

---

## 1. Temperature, Humidity, Pressure & Gas — BME680

A single **Bosch BME680** environmental sensor provides:

| Measurement | Unit    | Typical use                          |
|------------|---------|--------------------------------------|
| Temperature| °C      | Chamber / ambient temperature        |
| Humidity   | % RH    | Relative humidity                    |
| Pressure   | hPa     | Barometric pressure                  |
| Gas        | kΩ      | Gas resistance (VOC / air quality)   |

- **Chip:** [BME680](https://www.bosch-sensortec.com/products/environmental-sensors/gas-sensors/bme680/) (Bosch Sensortec)  
- **Datasheet:** [BST-BME680-DS001 (PDF)](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme680-ds001.pdf)  
- **Arduino library:** [Adafruit BME680 Library](https://github.com/adafruit/Adafruit_BME680)  
- **Adafruit breakout & guide:** [Adafruit BME680 — Humidity, Temperature, Barometric Pressure, VOC Gas](https://learn.adafruit.com/adafruit-bme680-humidity-temperature-barometic-pressure-voc-gas)

### FED4 wiring & bus

- **I²C:** Primary bus (`Wire`), **SDA = 8**, **SCL = 9** (see [FED4_Pins.h](https://github.com/KravitzLabDevices/FED4/blob/main/src/FED4_Pins.h)).  
- **Address:** `0x76`.

### FED4 API

| Function | Returns | Description |
|----------|---------|-------------|
| `getTemperature()` | `float` °C | Single read; `-1` on failure. |
| `getHumidity()` | `float` % | Single read; `-1` on failure. |
| `getPressure()` | `float` hPa | Single read; `-1` on failure. |
| `getGasResistance()` | `float` kΩ | Single read; `-1` on failure. |
| `getTempAndHumidity(float &temp, float &hum)` | `bool` | One BME read; fills temp (°C) and humidity (%). |
| `getAllBME680Data(float &temp, float &hum, float &pres, float &gas)` | `bool` | One BME read; fills temp (°C), humidity (%), pressure (hPa), gas (kΩ). |

Example temp/humidity data logged in a mouse cage over 10 days:
<img width="800" alt="image" src="https://github.com/user-attachments/assets/aa37546d-b70b-435e-88a7-aab0a4d8c8e0" />


---

## 2. Ambient Light — VEML7700

The **Vishay VEML7700** ambient-light sensor provides:

| Measurement | Unit | Description |
|-------------|------|-------------|
| Lux        | lx   | Illuminance (human-eye weighted). |
| White      | —    | Raw white light value.            |

- **Chip:** [VEML7700](https://www.vishay.com/en/optical-sensors/digital-output-amb-sensor/) — High-accuracy ambient light sensor (Vishay optical sensors).  
- **Datasheet:** [VEML7700 (PDF)](https://www.vishay.com/docs/84286/veml7700.pdf)  
- **Design note:** [Designing with VEML7700 (PDF)](https://www.vishay.com/docs/84323/designingveml7700.pdf)  
- **Arduino library:** [Adafruit VEML7700](https://github.com/adafruit/Adafruit_VEML7700)  
- **Adafruit breakout & guide:** [Adafruit VEML7700](https://learn.adafruit.com/adafruit-veml7700)

### FED4 wiring & bus

- **I²C:** Primary bus (`Wire`), **SDA = 8**, **SCL = 9**.  
- The library auto-detects the default I²C address.

### FED4 configuration

The library defaults to:

- **Gain:** `VEML7700_GAIN_2`  
- **Integration time:** `VEML7700_IT_800MS`  
- **Power save:** off  

This favors sensitivity in darker environments (e.g. animal housing).

### FED4 API

| Function | Returns | Description |
|----------|---------|-------------|
| `getLux()` | `float` lx | Illuminance; `-1` on invalid read. |
| `getWhite()` | `float` | Raw white; `-1` on invalid read. |
| `initializeLightSensor()` | `bool` | Init and config (called during `begin()`). |
| `reinitializeLightSensor()` | `bool` | I²C reset and re-init if the sensor stops responding. |

- **Logging:** `"Status"` logs include `Lux` and `White` in the CSV.

Example light readings in a mouse cage over 10 days:
<img width="800" alt="image" src="https://github.com/user-attachments/assets/5837c359-087e-4aa7-a59f-fe950e329015" />
