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
| Intruder alarm*          | 494 (B4)           | 1760 (A6)           |  |    repeated Sweep 0.5s  for 15 seconds     |
| Press GPIO0 >5 sec or send "indi" via BT serial         |EFGC DEF GABF AABCDE EFGC DEF GABF AABCDE EFGC DEF GGED GED GED GFEDC | |  |   Play Indiana Jones theme       |

*ONLY DURING RECORD/DETECT: If the accelerometer goes crazy, that means someone is playing with the device . Maybe good idea to scare animals or humans with it.