# For long trips and long winters
- Based on MeshCore mainline (not dev line) for **production-grade** stability
- Added PowerSaving features for repeaters, BLE / USB companions and room servers
- Repeaters / room servers can survive **long winters** even in Iceland and Denmark
- Companions can last 3 days (for ESP32) or even 1 week (for NRF52) for **long off-grid trips**

## 1. Repeaters and Room servers

## 2. BLE Companions
Enabled by default:
* PowerSaving 17.1: PowerSaving and RX PowerSaving

| Board | Power Reduction | Effective version|
|------|---------|--------|
| Heltec v3 | 23mA (18-44mA) | PowerSaving 17.1 |
| Heltec v4.2 | 35.6mA (32.7-58mA) | PowerSaving 17.1 |

## 3. USB Companions
| Board | Power Reduction | Effective version|
|------|---------|--------|
| Xiao C3 and Wio sx1262 for Xiao | 26.8mA => 14.4mA | PowerSaving 17.1 |
| Xiao Wio S3 | 57.5mA => 19.9mA | PowerSaving 17.1 |
| Xiao S3 and Wio sx1262 for Xiao | 53.3mA => 19.1mA | PowerSaving 17.1 |

## 4. Sensors
At uA, coming soon...