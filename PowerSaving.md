# PowerSaving ror long trips and long winters
- Based on MeshCore mainline (not dev line) for **production-grade** stability
- Added PowerSaving features for repeaters, BLE / USB companions and room servers
- Repeaters / room servers can survive **long winters** even in Iceland and Denmark
- Companions can last 3 days (for ESP32) or even 1 week (for NRF52) for **long off-grid trips**

## 1. Repeaters and Room servers


In plan:
* [ESP32] Support button press during powersaving on to turn on screen and to off devices
* [ESP32] Support Serial console during powersaving on.

## 2. BLE Companions
Enabled by default:
* PowerSaving 17.1: PowerSaving and RX PowerSaving
* Boards with USB CDC will have higher power consumption than those with dedicated serial chip (CP2102...)

| Board | Power Reduction (Avg) | Version|
|------|---------|--------|
| Heltec v3 | 112mA => 23mA | PowerSaving 17.1 |
| Heltec v4.2 (CDC) | 120mA => 35.6mA | PowerSaving 17.1 |

## 3. USB Companions
Enabled by default:
* PowerSaving 17.1: PowerSaving and RX PowerSaving
* Measured at USB cable
* Boards with USB CDC will have higher power consumption than those with dedicated serial chip (CP2102...)

| Board | Power Reduction (Avg) | Version|
|------|---------|--------|
| Heltec v4.2 (CDC) | 97.2mA => 34.5A | PowerSaving 17.1 |
| Xiao Wio S3 (CDC) | 57.5mA => 19.9mA | PowerSaving 17.1 |
| Xiao S3 and Wio sx1262 for Xiao (CDC) | 53.3mA => 19.1mA | PowerSaving 17.1 |
| Xiao C3 and Wio sx1262 for Xiao (CDC) | 26.8mA => 14.2mA | PowerSaving 17.1 |

## 4. Sensors
At uA, coming soon...