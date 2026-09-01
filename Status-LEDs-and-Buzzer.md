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
| Firmware uploading/flashing | fast flashing | fast flashing | Both LEDs flash in a fast interval |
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
| Press GPIO0 >5 sec or send "indi" via BT serial         |EFGC DEF GABF AABCDE EFGC DEF GABF AABCDE EFGC DEF GGED GED GED GFEDC | |  |   Play Indiana Jones theme       |

*The accelerometer going crazy means someone is handling the device. The siren is there to startle
them and to help anyone nearby locate it. It stops after 30 seconds so a device that has been carried
off does not flatten its battery or keep announcing its position — but **the alarm itself continues**,
reporting the device's GPS position over LoRa until it is cleared. Requires 24/7 mode (not duty
cycle) and `intruderCfg.enable`. Full description: [[Intruder Detection]]