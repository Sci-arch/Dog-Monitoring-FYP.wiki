# Hardware Setup (Pin Mapping)

| ESP32 Pin | Component | Protocol | Notes |
| :--- | :--- | :--- | :--- |
| GPIO 21 | SDA (I2C Bus) | I2C | Shared for OLED, MAX30102, MPU6500 |
| GPIO 22 | SCL (I2C Bus) | I2C | Shared for OLED, MAX30102, MPU6500 |
| GPIO 32 | INMP441 (SCK) | I2S | Audio serial clock |
| GPIO 33 | INMP441 (SD) | I2S | Audio serial data |
| GPIO 25 | INMP441 (WS) | I2S | Audio word select |
| GPIO 15 | DS18B20 | 1-Wire | Temperature probe |
| GPIO 2 | Red LED | Digital Out | Active-high alert |
| GPIO 5 | Buzzer | Digital Out | Active-low trigger |