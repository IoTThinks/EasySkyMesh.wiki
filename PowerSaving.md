# Up to 5× longer battery life for ESP32 and nRF52 MeshCore boards.
We can keep MeshCore networks and devices to run continously when we need them most:
- Repeaters / room servers can last 1+ week on 3000mAh battery. It has survived **long winters** in EU / US and even in Iceland and Denmark
- Companions can last 3 days (for ESP32) or even 1 week (for NRF52) for **long off-grid trips**
- Based on MeshCore mainline  for **production-grade** stability. Continuous contribution to MeshCore: [By IoTThinks](https://github.com/meshcore-dev/MeshCore/issues?q=(state%3Aopen%20OR%20state%3Amerged)%20is%3Apr%20author%3A%40IoTThinks).
- Source code: [here](https://github.com/IoTThinks/MeshCore)

## 1. Features:
- **PowerSaving**: The MCU (ESP32 / NRF52) enters light sleep to save power. The LoRa chip (SX1262 / LR1110) is always in listening mode. The LoRa chip will wakeup MCU to process packets without packet loss. **Down to 6mA** without GPS. 
- **GPS PowerSaving**: In repeaters / room servers, GPS will be on once at start at most 10 minutes, off and wakeup again once a day. In BLE and companions, GPS will be on at most 10 minutes, off and wakeup again after 5 minutes. **Removed 20mA** for repeaters with GPS and **reduced 75%** power for companions with GPS.
- **RX PowerSaving** (RXPS): The LoRa RX for listening will enter sleep mode to save power. The LoRa chip will be waken up by LoRa preamble signals and process incomming packets without packet loss. Reduced the last 6mA **down to 1mA**

### 1.1 Repeaters and Room servers
| Features | Quick Usage (CLIs) | Default | More Information |
|------|---------|--------|--------|
| PowerSaving | **powersaving on**, ``powersaving off`` and ``powersaving`` | ``off`` | [here](#21-powersaving) |
| GPS PowerSaving | ``powersaving on`` first. Then **gps on**  and ``gps``| ``off`` | [here](#22-gps-powersaving) |
| RX PowerSaving | **set radio.rxps balanced** and ``get radio.rxps`` | ``off`` | [here](#23-rx-powersaving) |
| Reboot interval | `get reboot.interval`, `set reboot.interval <hours>`.<br/>`hours`: 0-255. 0 is disabled | `0` (disabled) | To recover from LoRa deafness |
| Sensor configuration | ``sensor`` | | To know the sensor GPIOs |
| Return path for repeater| ``get outpath``, ``set outpath <hop1_hex,hop2_hex,...>``, `set outpath direct`, ``set outpath clear`` and ``set outpath flood`` | Inactive | [PR2586](https://github.com/meshcore-dev/MeshCore/pull/2586) |

<img height="384" alt="image" src="https://github.com/user-attachments/assets/4c8d2dd5-8568-4a94-b7ec-8f2742aa9021" />

Other features:
* Time is kept accross reboot. This is to keep the adverts running.
* Set dark theme for Heltec T096.

### 1.2 BLE / BLE Companions
* All PowerSaving features are enabled by **default**. RX PowerSaving is set as "balanced".
* Boards with USB CDC will have higher power consumption than those with dedicated serial chip (CP2102...)

Other features
* The uptime in m (minutes), h m (hours minutes) and d h (days hours) is shown on the left of the battery icon in the OLED.
<img height="384" alt="image" src="https://github.com/user-attachments/assets/c47cd334-7399-4fe3-ba9e-8efedd5154e7" />


## 2. How it works
### 2.1 PowerSaving
The MCU (ESP32 / nRF52) enters light sleep to reduce its power consumption, while the LoRa transceiver (SX1262 / LR1110) remains in continuous RX/listening mode. This allows the system to save significant MCU power without sacrificing LoRa packet reception. 
- [ESP32] UART Serial will be cut off in repeater / room server after powersaving on.
- [ESP32] Button pressing has not been supported in repeater / room server after powersaving on yet.

**How it works**
- MCU (ESP32 / nRF52) enters light sleep when idle.
- SX1262 / LR1110 stays in RX mode.
Received packet triggers an interrupt to wake the MCU.

**How it saves power**
- MCU sleeps when idle, reducing CPU power.
- LoRa remains active to monitor the channel.
- MCU wakes only when needed.

**How it receives without packet loss**
- LoRa continuously listens while MCU sleeps.
- Packet is received and buffered by the LoRa chip.
- MCU wakes after reception, so no RX gap is created.

### 2.2 GPS PowerSaving
GPS PowerSaving will on and off periodically to keep time syncronization for repeater / room server and location for BLE / USB companions:
* [RAK3401] GPS can not be power off in RAK3401 as the 3v3S power is shared between LoRa 1W modules and GPS modules.

**For repeaters**:
- Repeaters can sync time with GPS without extra 20mA due to GPS.
- GPS stays off most of the time and only wakes for time synchronization.
- Enable with powersaving on then gps on; check status with gps.
- GPS turns off immediately after a valid sync, or after 10 minutes, then waits 1 day before the next sync.
- GPS syncs once at boot; force sync with gps sync (gps on required).
- Valid time requires >5 satellites and year <2030.

**For companions**: 
- BLE / USB companions can track locations and sync time with only 10-20% extra compared to without GPS.
- GPS PowerSaving is enabled by default when you enable GPS in MeshCore app.
- Default GPS PowerSaving profile: Maximum 10 minutes to keep GPS on and sleep immediately when GPS is set. Sleep period is 5 minutes.

<img height="400" alt="image" src="https://github.com/user-attachments/assets/fe9a17ed-b7ee-4386-a3c0-5be7b55fed5b" /> <img height="400" alt="image" src="https://github.com/user-attachments/assets/c77a3428-ac1f-4ff7-996e-19df7588860b" /> <img height="400" alt="image" src="https://github.com/user-attachments/assets/590ded76-b782-4ad0-968d-f3bda04402b6" />

### 2.3 RX PowerSaving
RX PowerSaving periodically wakes the SX1262/LR1110 to listen for a short RX window, reducing power from ~6 mA to the mA range. When a preamble is detected, the radio stays awake to receive the full packet without packet loss, provided the preamble overlaps the RX window.
- Side effect: Repeaters with RXPS enabled are less affected by noises from cell towers. It may due to LoRa RX only wakes up periodically.

**How it works?**
- LoRa radio periodically wakes into RX, listens briefly, then sleeps.
- This repeats continuously instead of keeping RX active all the time.

**How it saves power?**
- RX is active only for short listening windows.
- The radio sleeps between windows, reducing RX power from around 6 mA to the mA range.

**How it receives without packet loss?**
- The radio wakes for an RX window and looks for the LoRa preamble.
- If the preamble is detected, it stays awake to receive the full packet.
- To avoid packet loss, the preamble must be long enough to overlap an RX window.