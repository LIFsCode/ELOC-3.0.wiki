
# ELOC Configuration & Status Reference

## Configuration (`getConfig`)

The device configuration can be read via the `getConfig` Bluetooth command and set via `setConfig`. Configuration is stored as JSON and can also be placed on the SD card as `/sdcard/eloctest.txt` to override settings at boot.

**Config loading priority:** SD card → SPIFFS → Code defaults

---

### `device` — Device Identity

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `fileHeader` | string | `"not_set"` | Custom header string written into WAV file metadata. Used to tag recordings with a project or deployment identifier. |
| `locationCode` | string | `"unknown"` | Short code identifying the deployment location (e.g., `"site_A3"`). |
| `locationAccuracy` | int | `99` | GPS accuracy of the location in meters. `99` = not set / unknown. |
| `nodeName` | string | `"ELOC_NONAME"` | Unique name for this ELOC node. Used in Bluetooth device name and LoRa identification. |

---

### `config` — General Device Settings

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `secondsPerFile` | int | `6000` | Duration of each WAV recording file in seconds before a new file is started. |
| `cpuMaxFrequencyMHZ` | int | `80` | Maximum CPU frequency in MHz. Must be ≥80 for SPI/SD card to work. Higher = more power, more processing. Only used while no recording mode runs, see [how the CPU clock is chosen](#how-the-cpu-clock-is-chosen). |
| `cpuMinFrequencyMHZ` | int | `80` | Minimum CPU frequency in MHz when idle (used with dynamic frequency scaling). Default `80` since V1.59; older units may still carry `10`. Only used while no recording mode runs, see [how the CPU clock is chosen](#how-the-cpu-clock-is-chosen). |
| `cpuEnableLightSleep` | bool | `false` | Automatic light sleep during idle periods. **Ignored since V1.59**: it hung the device (watchdog reset, unit back up not recording), so the firmware keeps it off even if a stored config says `true`. |
| `bluetoothEnableAtStart` | bool | `true` | Start Bluetooth on boot. Set `false` for unattended deployments to save power. |
| `bluetoothEnableOnTapping` | bool | `true` | Enable Bluetooth when the LIS3DH accelerometer detects a double-tap (field activation). |
| `bluetoothEnableDuringRecord` | bool | `true` | Keep Bluetooth active while recording. Set `false` to save power during long recordings. |
| `bluetoothOffTimeoutSeconds` | int | `360` | Auto-disable Bluetooth after this many seconds of inactivity (no BT connection). `0` = never auto-off. |

---

### `config.logConfig` — Persistent SD Card Logging

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `logToSdCard` | bool | `false` | Enable writing ESP log messages to a rotating log file on SD card. |
| `filename` | string | `"/sdcard/log/eloc.log"` | Path for the log file on SD card. |
| `maxFiles` | int | `10` | Maximum number of rotated log files to keep. |
| `maxFileSize` | int | `5242880` | Maximum size of each log file in bytes (default 5 MB). |

---

### `config.intruderCfg` — Intruder/Tamper Detection (Accelerometer)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enable` | bool | `false` | Enable intruder detection via the LIS3DH accelerometer. |
| `threshold` | int | `5` | Knocks required within the detection window to open a **candidate**. The comparison is "more than", so `5` means **six** knocks. `0` = disabled. (Before V1.73 the first knock was not counted, so the same value needed seven.) |
| `windowsMs` | int | `2000` | Detection window in milliseconds. Knocks are counted within this sliding window. |
| `armDelayS` | int | `300` | Grace period after a recording/detection mode is started — and after boot — during which knocks are **ignored entirely**, so a ranger mounting the device and fiddling with the strap cannot set it off. `0` = arm immediately. Since V1.74. |
| `settleMs` | int | `2000` | After a knock burst, ignore the accelerometer this long. The knocks themselves shake the board, and sampling through them would confirm every candidate on the strength of the knocking. Range 500–30000. Since V1.73. |
| `confirmWindowS` | int | `20` | How long a candidate waits for real movement before expiring back to idle. This is what makes knocks alone harmless. Clamped to at least `settleMs` + 2 s. Since V1.73. |
| `alarmIntervalS` | int | `60` | Seconds between LoRa alarm uplinks (each carrying the position) **while the device is moving**. A stopped device sends none at all. Clamped to a 60 s minimum. |
| `quietS` | int | `45` | Stillness before a moving device counts as stopped — at which point the GPS is powered down and the alarm uplinks stop. Range 10–3600. Since V1.73. |
| `alarmTimeoutH` | int | `24` | Hours with no movement at all before a latched alarm clears itself. `0` = never. Since V1.73. |
| `idleIntervalS` | int | `3600` | **Deprecated in V1.73** — a stopped device now transmits nothing on the alarm path, so there is no idle cadence left to configure. Still parsed and reported so older app builds keep working; the value is ignored. |

Knocks alone are **not** the full alarm since V1.73: a knock burst opens a candidate, and the device
has to actually move before GPS tracking and the stream of position messages start. Since V1.74 a
candidate does siren for 30 s and send **one** message, so interference is reported even when nothing
is stolen — and because the siren blinds the accelerometer, the movement-listening window does not
begin until it is over.

Knock detection is also suppressed entirely while a [[LoRa Signal Survey]] is running.

While a confirmed alarm is latched the heartbeat accelerates — see `lorawan.alarmUpLinkIntervalS`
below. That is what keeps a stopped device from looking dead now that its alarm uplinks are suppressed.

Detection is a **24/7-only** feature: it is disabled automatically whenever `dutyCycle.enable` is set.
See [[Intruder Detection]] for what the alarm does, what rangers see, and the LoRa payload.

---

### `config.battery` — Battery Monitoring

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `updateIntervalMs` | int | `600000` | Interval between battery voltage readings in milliseconds (default 10 minutes). |
| `avgSamples` | int | `10` | Number of ADC samples to average for each voltage reading. |
| `avgIntervalMs` | int | `0` | Delay between individual ADC samples in milliseconds. `0` = read as fast as possible. |
| `noBatteryMode` | bool | `false` | Set `true` when running from USB power only (no battery connected). Disables battery monitoring and low-battery warnings. |

---

### `config.lorawan` — LoRaWAN Communication

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `loraEnable` | bool | `true` | Enable LoRaWAN communication (SX1262 radio). |
| `upLinkIntervalS` | int | `43200` | Interval between periodic status ("heartbeat") uplinks, in seconds. **Default lowered from 86400 to 43200 (12 h) in V1.73**, so a device gives two life signs a day. |
| `alarmUpLinkIntervalS` | int | `3600` | Heartbeat interval while a **confirmed intruder alarm** is latched (1 h). A stolen device that has been put down sends no alarm uplinks at all — they only go out while it is moving — so this accelerated heartbeat is the only thing reporting that it is still alive, what its battery is doing and where it last was. It costs no GPS: the status message carries battery and recording state, not a position. Ignored if `0` or larger than `upLinkIntervalS`. Since V1.73. |
| `loraRegion` | string | `"AS923_2"` | LoRaWAN frequency plan region (e.g., `"EU868"`, `"US915"`, `"AS923_2"`). |
| `eventCooldownS` | int | `900` | Minimum seconds between event LoRa messages (default 15 min). `0` = legacy mode (send on every detection). |
| `eventEndTimeoutS` | int | `300` | Seconds without a detection before an active event is considered ended (default 5 min). |

---

### `config.inference` — AI Inference (Edge Impulse)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `threshold` | int | `85` | AI confidence threshold (0–100). A detection is counted when confidence ≥ this value. E.g., `85` = 0.85 confidence. |
| `observationWindowS` | int | `10` | Observation window in seconds. Detections are counted within this rolling window. |
| `requiredDetections` | int | `5` | Number of detections required within the observation window to trigger an event. |

---

### `config.dutyCycle` — Duty-Cycle Deep Sleep

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enable` | bool | `true` | Enable duty-cycle mode: alternate between deep sleep and active AI inference for battery life extension. |
| `sleepDurationS` | int | `120` | Deep sleep duration in seconds (range: 60–900). |
| `awakeDurationS` | int | `30` | Active inference duration in seconds per wake cycle (range: 20–120). |

---

### `config.surveyCfg` — LoRa Signal Survey (coverage mapper)

Firmware V1.72+. Walk or drive a route and map where a gateway can hear the device. Full procedure,
what the beeps mean and what files you get: [[LoRa Signal Survey]].

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enable` | bool | `false` | Start/stop a survey session. **Persists across a reboot** — an enabled survey resumes on its own and takes a reading straight away, so switch it off when you are done. Requires a joined LoRaWAN session and a mounted SD card. |
| `minDistanceM` | int | `25` | Send a point once the device has moved this far, in metres (range: 5–5000). This is what sets the resolution of the map: **25 m walking, 100 m driving**. A device standing still costs nothing. |
| `minIntervalS` | int | `10` | Floor on the time between points, in seconds (range: 5–3600). Only a floor — the per-spreading-factor duty-cycle limit below always wins over it. |
| `startSF` | int | `7` | Spreading factor the survey starts on (7–12). **Leave at 7**: it maps the worst case and converts to every higher setting by a fixed offset. |
| `adaptiveSF` | bool | `true` | Step up to SF9 → SF10 → SF12 after two unanswered link checks, and back down after two healthy ones — so the boundary still gets mapped once SF7 stops reaching. |
| `linkCheckEveryN` | int | `24` | Ask the network for a signal reading every Nth point (0 = only when you press *Measure here*). At 24 a two-hour session uses about ten downlinks, which is the whole daily fair-use allowance. |
| `audio` | bool | `true` | Beep the reading after every link check. See [[Status LEDs and Buzzer]]. |
| `buttonUplink` | bool | `true` | GPIO0 forces one extra point at the current position. Costs no downlink and returns no reading — it just makes sure this spot is recorded. |
| `sessionTimeoutMin` | int | `120` | Hard stop, in minutes (range: 1–1440). A forgotten survey would otherwise keep transmitting and flatten the battery. |
| `maxUplinksPerDay` | int | `400` | Transmission budget per local day; the session stops when it runs out. Counters survive a reboot. |
| `maxDownlinksPerDay` | int | `20` | Signal-reading budget per local day. When it runs out the survey keeps mapping but stops answering *Measure here*. |

The device also enforces its own minimum interval per spreading factor, which always overrides
`minIntervalS`: **SF7 10 s, SF9 25 s, SF10 45 s, SF12 180 s**. So a longer-range setting
automatically produces fewer points, with no action needed.

While a survey is running the device **suspends recording, AI detection, the intruder alarm and
duty-cycle sleep**, and the LoRa heartbeat and event messages are held back — nothing else competes
for the airtime budget.

---

### `mic` — Microphone & Audio Settings

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `MicType` | string | `"ns"` | Microphone type identifier. `"ns"` = not set. Used for metadata tagging. |
| `MicVolume2_pwr` | int | `-4` | Digital gain exponent. Each `+1` = ×2 amplitude (+6 dB), each `-1` = ÷2 amplitude (−6 dB). Defaults: ICS-43434=`-4`, DMM-4026-B-I2S-R=`-3`, SPH0645=`-3`. |
| `MicSampleRate` | int | `16000` | Audio sample rate in Hz. Supported: 4000–51600. APLL unreliable below 16000. |
| `MicUseAPLL` | bool | `false` | Clock the microphone from the Audio PLL. With `false` the I2S clock comes from the main PLL, which is exact at 16, 32 and 48 kHz too. **Since V1.82 recording-only mode (`recordOn_detectOff`, LoRa off, ≥16 kHz) uses the Audio PLL whatever this says**, because the power-saving CPU scaling in that mode only works with it; this setting applies to all other modes. Not below 16 kHz (APLL unreliable there). |
| `MicChannel` | string | `"Right"` | I2S channel selection: `"Left"`, `"Right"`, or `"Stereo"`. Depends on mic wiring (WS pin high/low). |

---

### Applying changes — live vs. restart required

Most settings changed via `setConfig` take effect immediately. Some are only read once at boot, so they
require a device restart to take effect. The Android app knows this list and shows a **"Device Restart
Required"** popup after changing one of them, offering to reboot the device via the [`reboot` command](ELOC-3.0-App-Interface#list-of-available-commands-and-responses).

**Apply live (no restart needed):** `secondsPerFile`, `logConfig.*`, `bluetoothEnableOnTapping` / `bluetoothEnableDuringRecord` /
`bluetoothOffTimeoutSeconds`, `intruderCfg.*`, `battery.noBatteryMode`, `lorawan.upLinkIntervalS` /
`lorawan.alarmUpLinkIntervalS`,
`inference.*`, `dutyCycle.*`, `surveyCfg.*`. Disabling `lorawan.loraEnable` also applies live.

**Requires a restart:** `cpuMaxFrequencyMHZ` / `cpuMinFrequencyMHZ` (switching the CPU clock
while Bluetooth runs would crash the radio, so a new value is stored and used from the next boot),
all `mic.*` fields (`MicSampleRate`, `MicUseAPLL`, `MicChannel`,
`MicVolume2_pwr`), `bluetoothEnableAtStart`, the `battery` averaging fields (`avgSamples`,
`updateIntervalMs`, `avgIntervalMs`), `lorawan.loraRegion`, and **enabling** `lorawan.loraEnable`.
`cpuEnableLightSleep` is ignored: automatic light sleep hung the device, so the firmware keeps it off.

> Note: while LoRa is enabled, dynamic frequency scaling and light sleep are forced off regardless of the
> `cpu*` settings, so those CPU fields have no visible effect until LoRa is disabled.

### How the CPU clock is chosen

The firmware picks the CPU clock from the recording mode; the `cpu*` fields only apply while no
recording mode runs.

| Mode | CPU clock |
|---|---|
| Any AI mode (`recordOn_detectOn`, `recordOff_detectOn`, `recordOnEvent`) | fixed 240 MHz |
| Recording only (`recordOn_detectOff`), LoRa off | scales between 10 and 80 MHz (20 and 80 at ≥30 kHz), since V1.82 |
| Recording only, LoRa on | `cpu*` fields, scaling off (fixed at `cpuMaxFrequencyMHZ`) |
| Nothing running | `cpu*` fields (scaling off while LoRa is enabled) |

While Bluetooth is connected the clock does not change; the new one applies when Bluetooth switches
off. Scaling in recording-only mode lowers the baseline current from about 27 mA to about 16 mA
(V1.82, measured on one unit). It makes the device's internal timers run a few percent fast: the GPS
wait on a duty-cycle wake is then about 28.5 s instead of 30 s, and log timestamps drift a little.
**Recordings and file names are not affected**: the audio clock and the clock behind the file names
are separate from the CPU clock (a 60-minute file holds exactly 3600 s of audio).

---

## Status (`getStatus`)

The device status is read via the `getStatus` Bluetooth command. All values are runtime/dynamic — they reflect the current device state. Values shown below are examples.

---

### `battery` — Battery State

| Field | Type | Example | Description |
|-------|------|---------|-------------|
| `type` | string | `"LiFePo"` | Detected battery chemistry (`"LiFePo"`, `"LiPo"`, or `"none"`). |
| `state` | string | `"normal"` | Battery state (`"normal"`, `"low"`, `"empty"`, `"full"`, `"no battery"`). |
| `SoC[%]` | float | `85.3` | State of Charge — estimated battery percentage remaining. |
| `voltage[V]` | float | `3.28` | Current battery voltage reading (calibrated if calibration data available). |

---

### `session` — Current Recording Session

| Field | Type | Example | Description |
|-------|------|---------|-------------|
| `identifier` | string | `"20260218_141500"` | Session folder name on SD card. Format: `YYYYMMDD_HHMMSS`. Persisted across duty-cycle sleep cycles. |
| `recordingState.val` | int | `4` | Recording state enum value. See mapping below. |
| `recordingState.state` | string | `"recordOff_detectOn"` | Human-readable recording state name. |
| `recordingTime[h]` | float | `0.0` | Hours of audio recorded since the last recording start. |

**Recording state enum values:**

| val | state | Description |
|-----|-------|-------------|
| 0 | `recInvalid` | Invalid/error state |
| 1 | `recordOff_detectOff` | Idle — no recording, no AI |
| 2 | `recordOn_detectOff` | Recording only (no AI) |
| 3 | `recordOn_detectOn` | Recording + AI inference |
| 4 | `recordOff_detectOn` | AI inference only (no recording) — typical for duty-cycle patrol mode |
| 5 | `recordOnEvent` | Event-triggered recording — AI detects, then records a single clip |

---

### `session.detection` — AI Detection Status

| Field | Type | Example | Description |
|-------|------|---------|-------------|
| `state` | bool | `true` | Whether AI inference is currently enabled/running. |
| `detectingTime[h]` | float | `0.125` | Total hours the AI has been actively inferring this session. |
| `detectedEvents` | int | `3` | Number of AI detection events triggered this session. |
| `aiModel` | string | `"Chain_ELOC"` | Name of the loaded Edge Impulse model. Empty string if AI not included in build. |

---

### `device` — Device Info

| Field | Type | Example | Description |
|-------|------|---------|-------------|
| `firmware` | string | `"ELOC-P_V1.54"` | Firmware version string. |
| `fwUpdateProto` | int | `1` | Bluetooth firmware-update protocol version. Present since V1.47; the app gates its update UI on this. |
| `buildVariant` | string | `"ei"` | Build flavour: `"ei"` for a build with AI detection (Edge Impulse or TFLite Micro) or `"no-ai"`. The app picks the matching release binary from this. |
| `otaSlotSize` | int | `8257536` | Size in bytes of the inactive OTA partition (the largest image that can be flashed over BT). Both slots are 0x7E0000 bytes. |
| `Uptime[h]` | float | `0.5` | Hours since last boot/wake. |
| `totalRecordingTime[h]` | float | `2.345` | Total hours of audio recorded since last reboot (across all sessions). |
| `time` | string | `"2026-07-21 14:32:05"` | Current device clock as a human-readable **local**-time string (timezone applied). |
| `epoch` | int | `1784824325` | Current device clock as a raw **UTC** epoch (seconds), so the app can detect drift against its own clock. |
| `timeSource` | string | `"gps"` | Who last set the wall clock: `"gps"` (disciplined by a GPS fix), `"app"` (set by the phone over Bluetooth), or `"build"` (never set — still at firmware build time). Since V1.54. Absent on older firmware. |
| `tzSource` | string | `"gps"` | Where the active timezone came from: `"app"` (set over Bluetooth, highest precedence), `"gps"` (derived from GPS-fix longitude), or `"default"` (compile-time `TIMEZONE_OFFSET`). Since V1.54. Absent on older firmware. |
| `SdCardSize[GB]` | float | `29.72` | Total SD card capacity in GB. |
| `SdCardFreeSpace[GB]` | float | `25.18` | Remaining free space on SD card in GB. |
| `SdCardFreeSpace[%]` | float | `84.72` | Remaining free space as a percentage. |

---

### `gps` — On-board GNSS Status

The ELOC's own GPS module (ATGM336H). To save power it runs in short **bursts** — powered on only long enough to grab a fresh fix, then gated off until the next re-sync interval (~1 h) — **except while a Bluetooth client (the app) is connected, when it is held powered continuously** so the app sees live data (since V1.54).

| Field | Type | Example | Description |
|-------|------|---------|-------------|
| `present` | bool | `true` | Whether GPS is compiled into this build (`USE_GPS`). When `false`, no other `gps` fields are sent. |
| `powered` | bool | `true` | Whether the module is powered/running right now. It is off between bursts, so this is `false` most of the time on an unconnected device. |
| `hasFix` | bool | `true` | Whether there is a **live** position fix — i.e. a fresh solution updated within the last ~3 s. Since V1.54 this is live-gated: it correctly returns to `false` when the sky view is lost. **On firmware ≤ V1.53 this latched `true` forever after the first fix** and could report a fix with 0 satellites. |
| `satellites` | int | `9` | Number of satellites currently tracked. Updates live; drops to `0` when the sky view is lost. |
| `timeSynced` | bool | `true` | Whether the device clock has ever been corrected from GPS UTC this power session. |
| `fixAge[s]` | int | `2` | Seconds since the position fix was last updated, or `-1` if the module has never had a fix. A large value with `hasFix:false` means the last-known `lat`/`lon` below are stale. Since V1.54. |
| `hdop` | float | `1.2` | Horizontal Dilution of Precision of the current live solution; `0.0` when there is no live fix. The app estimates horizontal accuracy as roughly `hdop × 5 m`. Since V1.54. |
| `lat` | float | `3.567123` | Latitude of the **last-known** fix (6 dp). Gated on a *latched* fix, so it may still be present while the live `hasFix` above is `false` (e.g. GPS just powered down, or the fix was lost indoors). Only present once a fix has ever been obtained. |
| `lon` | float | `98.678456` | Longitude of the last-known fix (6 dp). Same presence rule as `lat`. |

---

### `lora` — LoRaWAN Link Status

| Field | Type | Example | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Whether LoRa is enabled in the config (`config.lorawan.loraEnable`). |
| `joined` | bool | `true` | Whether the device has successfully joined the LoRaWAN network. |
| `hasSignalInfo` | bool | `true` | Whether signal-quality data (RSSI/SNR) is available. The `RSSI[dBm]` and `SNR[dB]` fields are only present when this is `true`. |
| `RSSI[dBm]` | float | `-85.5` | Received signal strength of the last downlink, in dBm. Only present when `hasSignalInfo` is `true`. |
| `SNR[dB]` | float | `7.2` | Signal-to-noise ratio of the last downlink, in dB. Only present when `hasSignalInfo` is `true`. |

---

### `intruder` — Intruder Alarm Status

Whether the knock-based anti-theft alarm is armed and whether it is firing right now. Added in V1.69;
older firmware sends no `intruder` section at all. See [[Intruder Detection]] for the full picture.

| Field | Type | Example | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | `config.intruderCfg.enable` as configured. |
| `armed` | bool | `true` | Effective state. `false` in duty-cycle mode even when `enabled` is `true`, because detection cannot run through deep sleep. |
| `alarmActive` | bool | `false` | An alarm is currently latched. It stays latched until detection is switched off or the device reboots. |
| `sirenActive` | bool | `false` | The buzzer is still sounding. Goes `false` 5 minutes after the trigger while `alarmActive` stays `true`. |
| `alarmAge[s]` | int | `0` | Seconds since the alarm triggered; `0` when there is no alarm. |
| `alarmInterval[s]` | int | `600` | Configured uplink cadence while the device is moving. |
| `idleInterval[s]` | int | `3600` | Configured cadence while it is parked. Since V1.70 — its absence is how the app knows `moving` is not reported. |
| `moving` | bool | `false` | Whether the device is currently being moved. Since V1.70; only meaningful while `alarmActive` is `true`. |

---

# Adjust Settings

The config loading priority is:

1. __SD card__ → `/sdcard/eloctest.txt` (highest priority)
2. __SPIFFS__ → `/spiffs/eloc.config` (fallback)
3. __Code defaults__ (built-in if no file found)


## From Android app
Download the [ELOC Control Panel](https://play.google.com/store/apps/details?id=de.eloc.eloc_control_panel_2&hl=en) (Android only), connect to the ELOC and click the gear icon on the top right corner to find all the settings.

## From SD card 

To force the ELOC booting with specific settings. You can add a `eloctest.txt` file to the root of the SD card. The ELOC checks during every boot for this file and adjusts the settings accordingly. The structure in this file is same as the JSON structure for `getConfig.json`
You only need to include the fields you want to change — the rest will use defaults. For example, to just change the mic sample rate and enable LoRa:

```json
{
  "mic": {
    "MicSampleRate": 32000
  },
  "config": {
    "lorawan": {
      "loraEnable": true
    }
  }
}
```

__Note:__ Changes made via Android APP (Bluetooth `setConfig` command) are written back to SPIFFS (`/spiffs/eloc.config`), not to the SD card file. The SD card file always takes priority over SPIFFS on the next boot. So after you change settings in the app and then reboot the ELOC. The settings from the SD card will overwrite your settings made from the app.
