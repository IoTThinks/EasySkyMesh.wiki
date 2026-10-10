# PowerSaving for long off-grid trips and long winters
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


## 2. Detailed Information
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

**Usage:**
- `get radio.rxps`
- `set radio.rxps off`
- `set radio.rxps on`
- `set radio.rxps conservative`
- `set radio.rxps balanced`: **Recommended / safe** for most cases
- `set radio.rxps <level>`
- `set radio.rxps level <level>`
- `set radio.rxps level <level> preamble <symbols>`: The sweet spot during testing is **set radio.rxps level 8 preamble 16**. The best power saving is `set radio.rxps level 10 preamble 32`. If you set preamble 32, the repeaters will only hear packets from MeshCore 1.16+ or PowerSaving 16+.
- `set radio.rxps <rx_us> <sleep_us>`

**Parameters:**
- `level`: `1-10`; higher levels use shorter receive windows and longer sleep windows.
- `symbols`: `16` or `32` preamble symbols.
- `rx_us`: receive-window duration in microseconds, `1000-30000000`.
- `sleep_us`: radio sleep duration in microseconds, `1000-30000000`.

**Repeater / Room server default:** `off`
**BLE / USB companionst:** Balanced profile (Level 5, preamble 16)

**Profiles:**
- `on` and `conservative`: level 1 with a 16-symbol preamble.
- `balanced`: level 5 with a 16-symbol preamble.
- A numeric level, or `level <level>`, automatically uses 32 preamble symbols for SF5-SF8 and 16 for SF9-SF12.
- `level <level> preamble <symbols>` explicitly fixes the preamble used in the calculation.
- Explicit `rx_us sleep_us` values select manual timing (`level=0`).

Level-based settings are recalculated after SF or bandwidth changes. Manual timings are not recalculated. Settings are persisted in `/prefs.json`. Companion firmware does not expose this text command and applies its fixed level 5 / preamble 16 profile at startup and after radio-parameter changes.

`get radio.rxps` reports:

```text
desired=<on|off>,effective=<armed|continuous>,supported=<yes|no>,
level=<0-10>,preamble=<0|16|32>,rx=<us>,sleep=<us>,
err=<RadioLib error>,fail=<count>[,erx=<us>,eslp=<us>]
```

- `desired` is the saved user setting.
- `effective=armed` means receive duty-cycle is active.
- `effective=continuous` means RXPS is disabled, unsupported, or the last arm attempt fell back to continuous RX.
- `fail` counts failed arm operations; each one falls back to continuous RX. `clear stats` resets both this total and the consecutive-failure backoff, granting three fresh arm attempts.
- `erx` and `eslp` appear only when the driver had to clamp the requested periods, and report the effective periods after driver clamping. On LR1110 the RX window is stretched when `2*rx + sleep` would not cover the extended period Semtech requires, so the real duty cycle can be less economical than `rx`/`sleep` suggest.
- RXPS is currently supported by the SX1262 and LR1110 wrappers. Other radios remain in continuous RX and reject attempts to enable RXPS.
- There is intentionally no RXPS watchdog, watchdog command, or periodic recovery. Recovery is limited to the immediate continuous-RX fallback after an arm error. After 3 consecutive arm failures the node stops retrying on every RX restart and stays in continuous RX until the RXPS configuration is set again or `clear stats` grants a fresh set of attempts.
- On boards with a host-controlled RXEN pin, the RF switch is held in receive mode for the whole duty cycle (otherwise the node would be deaf). An external LNA on that pin therefore stays biased during the sleep windows, so the real power saving is smaller than the `rx`/`sleep` ratio implies.

## 3. Test Results
Testing procedure:
* Measure the power consumption at the battery cable to have most accurate result.
* For Heltec v4.3, 4.3R8, T096 and Tracker v2, you may set **FEM off** to save 10mA: `set radio.fem.rxgain off`
* For Heltec v4.3, 4.3R8, T096 and Tracker v2, you may use **femoff** version to save 10mA.
* GPS is off in MeshCore app for companions and by CLI `gps off` for repeaters

| Board | powersaving off<br/>set radio.rxps off | powersaving on<br/>set radio.rxps off | powersaving on <br/>set radio.rxps balanced | powersaving on <br/>set radio.rxps level 10 preamble 16 |
| --- | --- | --- | --- |  --- |
| Heltec T096 repeater | 15.3mA | 9.1 mA | 4.6-8.8mA | 2.8-8.4mA |
| Heltec T114 repeater | 14mA | 7.9mA | 3.4-7.5mA | 1.6-7.3mA |
| Heltec v4.2 repeater<br/>(FEM always on) | 50mA | 14.5mA | 9.9-13.9mA | 8.0-13.4mA |
| Heltec v4.3 repeater | - | - | - | - |
| RAK4631 repeater | 8.8mA | 6.0mA | 2.4-5.8mA | **0.9**-6.0mA |
| ProMicro NRF52840 + SX1262 | 14mA | 7.9mA | 4.7-6.2mA | 2.6-4.7mA |
| L1 Pro (BLE) | - | - | **18 days**<br/>(GPS off) | - |
| T-Echo Lite (BLE) | - | 9.6-13.4mA | 4.7-13.4mA | - |
| T1000e (BLE) | 1 day<br/>(11.45mA) | 2 days<br/>(8.59mA) | 3 days<br/>(6.98mA) | - |
| Heltec v3 (BLE) | 112mA | - | 23mA<br/>(4 days on 3000mAh) | - |
| Heltec v4.2 (BLE) | 120mA | - | 35.6mA | - |
| Heltec v4.2 (USB) | 97.2mA | - | 34.5A | - |
| Heltec v4.3R8 (BLE) | 1xxmA | - | 36.7mA | - |
| RAK WisMeshTag (BLE) | 9.38mA | 6.76mA | **4.89mA**<br/>28.60mA (GPS on) | - |
| Seeed X1 (BLE) | - | - | **2.9mA** at USB | - |
| Xiao Wio S3 (USB) | 57.5mA | - | 19.9mA | - |
| Xiao S3 and Wio sx1262 (USB) | 53.3mA | - | 19.1mA | - |
| Xiao C3 and Wio sx1262 (USB) | 26.8mA | - | 14.2mA | - |