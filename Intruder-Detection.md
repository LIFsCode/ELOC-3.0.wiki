# Intruder Detection (anti-theft / tamper alarm)

An ELOC hangs in the forest for months, unattended, and it is worth money. Intruder detection is the
answer to "someone found my device": the on-board accelerometer notices the device being handled, the
buzzer sounds a siren, and the device starts reporting **its own GPS position over LoRa** so a team can
follow where it is being taken.

It is a separate mechanism from the AI detector. The AI listens for elephants, chainsaws and gunshots;
intruder detection watches the device itself. Both can run at the same time.

---

# For rangers and field teams

## Switching it on

In the ELOC app, open the device, find the **Intruder Detection** card and turn the switch on.

> **Intruder detection only works in 24/7 mode.** If the device is running a duty cycle (sleeping
> between recording windows), detection is switched off automatically — the device is in deep sleep
> most of the time and cannot feel anything. The app will still show the switch as on, but the device
> reports it as not armed.

Nothing else is needed. The defaults are sensible; the settings below are for tuning.

## What sets it off

**Seven or more taps on the case in quick succession** (each within 2 seconds of the last). That is
what someone taking the device down feels like — knocking, unclipping, dropping it in a bag.

A **normal double-tap to wake Bluetooth does not set off the alarm.** You need a run of rapid taps, so
you can keep using the knock-to-connect gesture as usual.

## What happens then

| | |
|---|---|
| **Immediately** | The buzzer starts a rising **siren** — a tone sweeping up over a second, a short silence, over and over. A LoRa alarm message with the device's GPS position goes out straight away. |
| **For 30 seconds** | The siren keeps sounding. It is meant to startle whoever picked the device up and to help anyone nearby find it. |
| **After 30 seconds** | **The siren stops. The alarm does not.** A device being carried off should not keep beeping — that flattens the battery and tells the thief exactly where it is. It keeps reporting silently. |
| **While it is moving** | A position message every **10 minutes** (default), with the GPS running so each position is fresh. |
| **Once it has been still for 5 minutes** | The GPS is powered **off** and the device reports every **hour** instead, repeating its last known position. It never goes silent — a device that stops transmitting could equally have been destroyed, and you would not be able to tell the difference. |
| **When it is moved again** | GPS back on, back to the 10-minute cadence, within a couple of minutes. |

The alarm **stays on until you clear it**. It does not time out. To clear it, connect with the app and
switch Intruder Detection off (switch it back on afterwards to re-arm), or reboot the device.

## What you see in ELOC management

Intruder alarms are **blue** everywhere, so they can never be confused with an AI detection (red/orange):

- **Dashboard → Recent Alerts** — a blue row, `intruder – eloc-00246`, with the reported position,
  whether the device was `moving` or `parked`, and how old its GPS fix was.
- **LoRa map** — the device marker turns blue, and every position it has reported is drawn as a
  **dashed blue track**, oldest to newest, with a shield marker on the most recent one. Filled dots are
  positions reported while it was moving; hollow dots are ones reported while it sat still.
- **Device panel** — last alarm, the reported position, battery at the time of the alarm, `moving` /
  `parked`, the fix age, and a **Show track** button that zooms the map to the whole track.
- **Alert timeline** and the replay animation show intruder alarms in blue as well.

The device's own marker stays at its **registered** position (the one uploaded from the app when it was
deployed), so the line between that and the track shows how far the device has been carried.

> **Reading the fix age.** "fix 45 min old" means the coordinates are where the device last managed a
> GPS solution, not necessarily where it is now. On a parked device that is expected — the GPS is off.
> On a moving device it usually means poor sky view (inside a bag, a building or a vehicle).

## What you see in the app

The Intruder Detection card has an **Alarm** row:

| Shows | Meaning |
|---|---|
| `Not triggered` | Armed, nothing has happened. |
| `ACTIVE · siren on (12s)` | Alarm went off 12 seconds ago, siren still sounding. |
| `ACTIVE · moving (18m)` | Alarm 18 minutes ago, siren finished, device still being carried. |
| `ACTIVE · parked (3h 20m)` | Alarm 3 h 20 min ago, device sitting still somewhere. |
| `Off while duty cycle is on` | Detection is enabled but suppressed, because the device is in duty-cycle mode. |

## Settings

All of these are in the app's Intruder Detection card (and in Device Settings).

| Setting | Default | What it does |
|---|---|---|
| **Enabled** | off | Arms the detection. |
| **Threshold** | 5 | How many rapid taps are needed. Lower = more sensitive (and more false alarms from branches, animals, heavy rain on a loose mount). |
| **Detection Window** | 2000 ms | How close together the taps must be to count as a run. |
| **Alarm Interval** | 10 min | How often the device reports its position **while it is moving**. Shorter tracks more closely but costs battery and LoRa airtime. Minimum 60 s. |
| **Idle Interval** | 1 h | How often it reports **once it has been sitting still**. Set this to the alarm interval or lower to switch the power saving off and always report at the fast rate. |

## Things worth knowing

- **The buzzer shakes the accelerometer.** They share a board. The firmware deliberately ignores taps
  while the buzzer is sounding and for a second afterwards, otherwise the siren would keep re-triggering
  itself and every Bluetooth connect beep would look like knocking.
- **Battery.** During an alarm the GPS is the dominant drain, not the radio — which is why a parked
  device powers it down. A device that is genuinely being carried around all day will use noticeably
  more battery than one sitting on a tree.
- **LoRa coverage.** The alarm messages need a gateway in range like any other uplink. Out of coverage
  the device still sirens, still tracks, but nothing arrives until it passes a gateway again.

---

# For developers

## Trigger chain

| Stage | Where |
|---|---|
| LIS3DH configured for **z-axis double-tap**, threshold 30, ±2 g, 400 Hz, HPF on | `lib/ElocHardware/src/config.cpp` (`lis3dh_click_config`) |
| INT1 → `GPIO12` → ISR → `gpio_evt_queue` → `wakeup_task` (the same task that handles knock-to-wake-Bluetooth) | `lib/Commands/src/BluetoothServer.cpp` |
| Knock counting and the alarm latch | `ElocSystem::notifyStatusRefresh()` |
| Siren + auto-off | `ElocSystem::updateIntruderSiren()` |
| Moving/parked state | `ElocSystem::updateMotionState()` / `isDeviceMoving()` |
| Alarm uplinks and cadence | `ElocLora::ElocLoraLoop()` / `sendIntruderAlarmMessage()` |
| GPS power while alarming | `manageGpsWhileAwake()` in `src/main.cpp` |

**Counting rule:** each knock arriving within `windowsMs` of the previous one increments a counter; a
longer gap resets it. The alarm latches when the counter **exceeds** `threshold`. The first tap only
starts the sequence, so with the default threshold of 5 it takes 7 taps.

**Gating:** detection is treated as disabled whenever `dutyCycle.enable` is set, and an already-active
alarm is cleared in that case. An EXT1 knock-wake from deep sleep was implemented and **reverted** — the
buzzer's vibration false-triggered the knock sensor, and a knock-wake boot brings up BT + LoRa + GPS,
which leaves too little internal heap for the Edge Impulse DSP (`EIDSP_OUT_OF_MEM`).

## Motion gating (V1.70)

The accelerometer's data registers are high-pass filtered (`lis3dh_config_hpf(..., data = true)`), so
gravity is already removed: a device standing still reads near zero on every axis.

| Constant | Value | Meaning |
|---|---|---|
| `C_MOTION_SAMPLE_MS` | 250 ms | Accelerometer read cadence, only while an alarm is active. |
| `C_MOTION_THRESHOLD_G` | 0.08 g | Per-sample magnitude that counts as movement. |
| `C_MOTION_QUIET_MS` | 5 min | Stillness required before the device counts as parked. |

The thresholds are deliberately generous. Calling a parked device "moving" costs one extra interval of
battery; calling a moving device "parked" would stop the position updates that are the point of the
alarm. A device that has just been knocked counts as moving until it has actually been still, so the
first sample cannot park it and power the GPS down.

Buzzer coupling is handled the same way as for knocks: samples taken while the buzzer is sounding (and
for 1 s afterwards, `C_BUZZER_KNOCK_GUARD_MS`) are discarded.

## Siren (V1.69)

A rising sweep from 600 Hz to 1800 Hz over `C_SIREN_SWEEP_MS` (1000 ms), then `C_SIREN_GAP_MS` (200 ms)
of silence, repeating, for `C_INTRUDER_SIREN_DURATION_MS` (30 s in V1.71; 5 min in V1.69/V1.70) from
the trigger. It is driven by
re-issuing `EasyBuzzer.beep(freq)` on every status cycle, so the generic `EasyBuzzer.update()` is
suppressed while the siren owns the buzzer.

## LoRa payload — `msgType 2`

21 bytes, big-endian:

| Byte(s) | Content |
|---|---|
| 0 | `(msgType << 4) \| msgVers` — msgType `2` |
| 1–8 | int64 device epoch timestamp |
| 9 | flags: **bit0** = GPS fix available (lat/lng valid), **bit1** = device is moving (V1.70) |
| 10–13 | int32 latitude × 1e5 (0 without a fix) |
| 14–17 | int32 longitude × 1e5 (0 without a fix) |
| 18 | battery SoC, percent |
| 19–20 | uint16 fix age in seconds (`0xFFFF` = no fix) |

Cadence: sent immediately on trigger, then every `alarmIntervalS` while moving or `idleIntervalS` while
parked (`idleIntervalS` is only used when it is greater than `alarmIntervalS`). Both are clamped to a
60 s minimum; a failed uplink is retried after 60 s.

> ⚠️ **The TTN console payload formatter must be updated by hand** from
> `payload-formatters/radiolib-uplink-formatters.js` (`case 2`). Without it, msgType 2 arrives
> undecoded and the Cloud Function files it under `other` — no alarm, no position, nothing on the map.

## Backend and Firestore

| Path | Content |
|---|---|
| `the_things_network/intruder/{deviceId}/*` | Raw uplink record, one document per alarm message. |
| `device_status_cache/{deviceId}.lastIntruderAlert` | `{ timestamp, hasFix, latitude, longitude, battery, fixAgeS, moving }` |
| `device_status_cache/{deviceId}.lastIntruderSeen` | TTN `received_at` (ms) of the last alarm. |
| `alert_history/*` | One document per alarm with `label: "intruder"`, `confidence: 100`, and the position, fix age and moving flag. This is what the dashboard, the map track and the CSV export read. |

An intruder uplink also un-hides a device that was hidden from the map list.

## `getStatus` → `intruder` (V1.69+)

| Field | Type | Description |
|---|---|---|
| `enabled` | bool | `intruderCfg.enable` as configured. |
| `armed` | bool | Effective state — `false` in duty-cycle mode even when `enabled` is `true`. |
| `alarmActive` | bool | An alarm is currently latched. |
| `sirenActive` | bool | The buzzer is still sounding (the first 30 seconds only). |
| `alarmAge[s]` | int | Seconds since the alarm triggered; `0` when there is no alarm. |
| `alarmInterval[s]` | int | Configured moving cadence. |
| `idleInterval[s]` | int | Configured parked cadence (V1.70). Absent on older firmware, which is also how the app knows whether to trust `moving`. |
| `moving` | bool | Current motion state (V1.70). Only meaningful while `alarmActive` is true. |

## Version history

> V1.69 to V1.71 live on the `EDsteve/Patrol` branch and have not been published as a release yet.

| Version | Change |
|---|---|
| **V1.43** | Intruder alarm over LoRa (`msgType 2`) with GPS position, repeated every `alarmIntervalS`. GPS held powered and duty-cycle sleep blocked while an alarm is active. |
| **V1.69** | Swept siren replacing the single 494 Hz beep, with an auto-off (the alarm itself continues). `intruder` section added to `getStatus`. |
| **V1.70** | Motion gating: the GPS is powered down and reporting backs off to `idleIntervalS` once the device has been still for 5 minutes, resuming on movement. `moving` flag added to the payload (flags bit1), `getStatus` and Firestore. |
| **V1.71** | Siren shortened from 5 minutes to **30 seconds**. |

## Known limitations

- **The alarm latches.** Nothing clears it except disabling detection (or enabling the duty cycle) via
  the app, or a reboot. This is deliberate — a stolen device should keep reporting — but it means a
  false alarm keeps transmitting until someone visits the device.
- **24/7 only**, as above.
- **No knock-wake from deep sleep**, as above.
- `fixAgeS` is capped at 65534 s in the payload.

## See also

- [[Settings ‐ Config & Status]] — every `intruderCfg` field and the `intruder` status block
- [[Status LEDs and Buzzer]] — what the device sounds like in other states
- [[TTN connections]] — payload formatters and the TTN application setup
