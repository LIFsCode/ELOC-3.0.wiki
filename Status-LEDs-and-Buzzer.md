This is just an idea of how it should work. But things will be changed for sure after we get experience in real life with it.

# Status LEDs:

| Function | Status LED | Battery LED | Description |
|----------|------------|-------------|-------------|
| Booting  | Alternating | Alternating  | Status LED and Battery LED alternating |
| BT ready (not connected) | ON | Off | Status LED constantly ON |
| BT connected | ON | ON | Status LED and Battery LED both ON |
| Recording | Flashes (100ms per second) | OFF | Flashes for 30 seconds, reactivatable with knock sensor |
| Detecting | OFF | Flashes (100ms per second) | Flashes for 30 seconds, reactivatable with knock sensor  |
| Recording and Detecting | Flashes (100ms per second) | Flashes (100ms per second) | Flashes for 30 seconds, reactivatable with knock sensor  |
| No SD card | flash fife times for 50ms every second | flash fife times for 50ms every second | Flashing at the sam time  |
| Battery Low * | flash three times for 50ms every 5 seconds | flash three times for 50ms every 5 seconds | Flashing at the sam time  |
| Firmware installing | Fast flashing (100 ms on, 100 ms off) | Fast flashing (100 ms on, 100 ms off) | While the ELOC installs new firmware from its SD card at start-up. This happens after an SD-card update and after an app update. While the app is still sending the firmware over Bluetooth, the LEDs show *BT connected*. See [[Firmware Update & Initial Flashing with NVS]]. |
| Firmware update done | ON for 3 seconds | OFF | Then the ELOC restarts with the new firmware |
| Firmware update refused or failed | Very fast flashing (40 ms), about 2 seconds | Very fast flashing (40 ms), about 2 seconds | Both at the same time. The ELOC then carries on with its old firmware. |
| Sleep | OFF | OFF | All LEDs OFF |

*NOTE: The ELOC should have a battery threshold where it brings the ELOC to sleep and wakes up again when the battery is full enough. Not implemented yet, but the "Battery Low" is active, when the battery voltage is under that threshold.

# Buzzer

| Function                 | Tone 1 in Hz | Tone 2 in Hz | Tone 2 in Hz | Description |
|--------------------------|----------------|----------------|----------------|-------------|
| Booting                  |                |                |                | No sound    |
| **BT ready** (not connected) | 261 (C4)           | 523 (C5)          |                |    play once, maybe 100ms each tone?       |
| **BT turnd off** |     523 (C5)       |  261 (C4)         |                |    play once, maybe 100ms each tone?       |
| BT connected             |                |                |                |             |
| **Recording**            | 261 (C4)             |           |           | play every second for 5 times (fade out possible?)|
| **Detecting**            |   392 (G4)        |          |            | play every second for 5 times (fade out possible?) |
| **Battery Low**          | 261 (C4)            | 98 (G2)            |   | play twice, sweep 0.5 sec, triggered by knock sensor    |
| **Intruder alarm*** | 600 sweeping to 1800 |  |  | Rising sweep over 1 s, then 200 ms of silence, repeated for 30 seconds from the trigger (V1.71; 5 minutes in V1.69/V1.70, a single 494 Hz beep before that). |
| **Signal survey reading** | 175 / 440 / 587 / 740 / 880 / 1175 | | | Spoken as a **count**: level N = N short beeps of 70 ms, with the pitch rising too. "No answer" is one long 400 ms tone at 175 Hz. One extra short tick at 1568 Hz means two or more gateways heard the transmission. See below. |
| **Microphone self-test** | 2700 | 4000 | 5400 | After 1.5 s of silence: 0.6 s per tone with 0.6 s pauses, the three tones twice (V1.82+; V1.81 played 1000, 2700 and 4000 Hz). From V1.83 the whole sequence plays a second time when the first run finds something. Sent with `setMicTest`, see [Microphone self-test](ELOC-3.0-App-Interface#microphone-self-test). |
| Press GPIO0 >5 sec or send "indi" via BT serial         |EFGC DEF GABF AABCDE EFGC DEF GABF AABCDE EFGC DEF GGED GED GED GFEDC | |  |   Play Indiana Jones theme       |

*The accelerometer going crazy means someone is handling the device. The siren is there to startle
them and to help anyone nearby locate it. It stops after 30 seconds so a device that has been carried
off does not flatten its battery or keep announcing its position — but **the alarm itself continues**,
reporting the device's GPS position over LoRa until it is cleared. Requires 24/7 mode (not duty
cycle) and `intruderCfg.enable`. Full description: [[Intruder Detection]]

## Signal survey reading

While a [[LoRa Signal Survey]] is running, the device beeps a reading after every link check — the
ones you request with *Measure here*, and the periodic automatic ones. **Count the beeps: more beeps
and a higher pitch is better signal.**

| You hear | Level | Meaning |
|---|---|---|
| One long low tone, 175 Hz, 400 ms | — | **No answer.** In practice: out of range. |
| 1 short beep, 440 Hz | 1 | Marginal — packets will drop here |
| 2 short beeps, 587 Hz | 2 | Weak |
| 3 short beeps, 740 Hz | 3 | Usable |
| 4 short beeps, 880 Hz | 4 | Good |
| 5 short beeps, 1175 Hz | 5 | Excellent |
| …followed by one short 1568 Hz tick | | Two or more gateways heard it — a better site than one that only reaches a single gateway |

The count is deliberate rather than a rising pitch alone: people count reliably and judge absolute
pitch badly, and a count needs no reference tone to interpret. These frequencies avoid the ones
already in use above.

> **Wait for the beep to finish before knocking on the device.** The buzzer shakes the accelerometer,
> so knocks are ignored while it sounds and for about a second afterwards.
