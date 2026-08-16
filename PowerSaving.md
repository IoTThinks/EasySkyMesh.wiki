# For long trips and long winters
- Based on MeshCore mainline (not dev line) for **production-grade** stability
- Added PowerSaving features for repeaters, BLE / USB companions and room servers
- Repeaters / room servers can survive **long winters** even in Iceland and Denmark
- Companions can last 3 days (for ESP32) or even 1 week (for NRF52) for **long off-grid trips**

## 1. Base PowerSaving
### 1.1 Repeaters and Room servers

### 1.2 BLE Companions

### 1.3 USB Companions
| Board | PowerSaving | Effective version|
|------|---------|--------|
| Xiao Wio S3 | 53.3mA => 19.1mA | PowerSaving 17.1 |
| Xiao S3 and sx1262 | 53.3mA => 19.1mA | PowerSaving 17.1 |

## 2. GPS PowerSaving

## 3. RX PowerSaving

## 4. Sensor PowerSaving
Coming soon...
- Sensors will stay in deepsleep at uA for years
- Wake up to send sensor messages
- Send alerts on incidents
- Respect strict duty cycle for fair usage
- ...


