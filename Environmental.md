# FED4 Environmental Sensing: Temperature, Light, Humidity & Gas

The FED4 monitors **temperature**, **humidity**, **pressure**, **gas** (air quality), and **ambient light** via two integrated sensors. By default values are polled and logged every 10 minutes.

---

## 1. The BME680 environmental sensor provides:

| Measurement | Unit    | Typical use                          |
|------------|---------|--------------------------------------|
| Temperature| °C      | Chamber / ambient temperature        |
| Humidity   | % RH    | Relative humidity                    |
| Pressure   | hPa     | Barometric pressure                  |
| Gas        | kΩ      | Gas resistance (VOC / air quality)   |

- **Chip:** [BME680](https://www.bosch-sensortec.com/products/environmental-sensors/gas-sensors/bme680/) (Bosch Sensortec)  
- **Arduino library:** [Adafruit BME680 Library](https://github.com/adafruit/Adafruit_BME680)  
- **Adafruit breakout & guide:** [Adafruit BME680 — Humidity, Temperature, Barometric Pressure, VOC Gas](https://learn.adafruit.com/adafruit-bme680-humidity-temperature-barometic-pressure-voc-gas)

Example Temp/Humidity data logged in a mouse cage over 10 days:
<img width="800" alt="image" src="https://github.com/user-attachments/assets/aa37546d-b70b-435e-88a7-aab0a4d8c8e0" />


---

## 2. The **Vishay VEML7700** ambient-light sensor provides:

| Measurement | Unit | Description |
|-------------|------|-------------|
| Lux        | lx   | Illuminance (human-eye weighted). |
| White      | —    | Raw white light value.            |

- **Chip:** [VEML7700](https://www.vishay.com/en/optical-sensors/digital-output-amb-sensor/) — High-accuracy ambient light sensor (Vishay optical sensors).  
- **Arduino library:** [Adafruit VEML7700](https://github.com/adafruit/Adafruit_VEML7700)  
- **Adafruit breakout & guide:** [Adafruit VEML7700](https://learn.adafruit.com/adafruit-veml7700)

Example light readings in a mouse cage over 10 days in a facility with a 12/12 light/dark cycle:
<img width="800" alt="image" src="https://github.com/user-attachments/assets/5837c359-087e-4aa7-a59f-fe950e329015" />
