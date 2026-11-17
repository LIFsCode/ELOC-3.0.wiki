There are three ways to put firmware on an ELOC:

| Way | For | Works on |
|---|---|---|
| [From the app, over Bluetooth](#update-from-the-app-bluetooth) | Field techs at the device. No PC, the device stays closed. | Devices already running **V1.47 or newer** |
| [From the SD card](#update-from-the-sd-card-manual-update) | Anyone. No app needed. | Every firmware version |
| [USB flashing, including NVS](#initial-flashing-including-nvs) | Developers, and production of new devices | Every device. Needs a PC and a programming adapter. |

# Where to get the firmware

All firmware is published on the [Releases page](https://github.com/LIFsCode/ELOC-3.0/releases).
Releases marked **Pre-release** are test builds.

From `ELOC-P_V1.68` on, every release carries the same firmware under two names:

- `elocupdate.bin` is for the SD card. The ELOC looks for exactly this name.
- `ELOC-P_V1.xx-ei.bin` is for the app. The `-ei` tells the app this is the build with AI detection.

Older releases (up to `Release/V1.4`, which contains V1.41) only have `elocupdate.bin`. The app's
automatic offer skips those, but you can still pick the file by hand in the app (see below) or use the SD card.

The version an ELOC runs is shown on the app's status page and in `getStatus` → `device.firmware`.

# Update from the app (Bluetooth)

The app sends the firmware to the ELOC over Bluetooth. The ELOC stores it on its SD card, checks it, and
installs it while restarting. Nothing has to be opened or unplugged.

## What you need

- **Firmware V1.47 or newer** on the ELOC. Older firmware does not offer the update over Bluetooth:
  update it once [from the SD card](#update-from-the-sd-card-manual-update).
- **ELOC app 5.43 or newer** for the Firmware Update screen. The automatic offer of new releases (the
  update card) needs **5.44 or newer**.
- Recording and AI detection **stopped**. If they are running, the app offers a *Stop recording* button.
- An **SD card** in the ELOC with at least the firmware's size plus 1 MB free.
- A **battery of at least 3.1 V (LiFePO₄) or 3.5 V (LiPo)**. Below that the ELOC refuses, because
  losing power halfway through installing is exactly what has to be avoided. A device running without a
  battery (USB or bench supply) is not checked.

## Getting a release onto the phone

Do this while the phone has internet, for example in town. Installing works offline later.

- Open the app's home screen while online. The app checks GitHub for a new release (at most every
  6 hours, or 30 minutes after a failed check), downloads it and verifies it.
- By default only full releases are offered. To get pre-releases (test builds) as well, switch on
  **Preferences → Beta firmware releases**. If you switch it off again, the app can drop an
  already-downloaded pre-release at its next check.

## Installing

Connect to the ELOC as usual. There are two ways in:

- **The update card.** If the phone holds a newer release than the ELOC runs, a card *Firmware
  ELOC-P_V1.xx available* appears at the top of the device's status page. *What's new* shows the release
  notes. Tap **Install**. Dismissing the card hides that version for this ELOC until a newer one is
  published.
- **Device Settings → Advanced → Firmware Update.** Shows the installed version and the downloaded
  release, if there is one. **Choose firmware file…** installs any `.bin` stored on the phone,
  **older versions too (downgrade)**. The file name has to contain `-ei` (AI build) or `no-ai`, so the
  app can match it to the device. If it contains neither, the app warns you and leaves the check to you.

Confirm the dialog, which shows *from* and *to* version. Then:

1. The app sends the firmware and shows progress, speed and time left. Keep the phone near the ELOC.
   The phone's screen may turn off.
2. The ELOC restarts and installs the firmware from its SD card. **Both LEDs flash fast** while it
   does, for under a minute. Then it restarts again.
3. The app reconnects by itself (it keeps trying for about 2.5 minutes) and checks the version the ELOC
   now reports.

If Bluetooth drops during step 1, the app reconnects and carries on. If it gives up, start the update
again later: it continues from where it stopped, because what was already received stays on the SD
card. Cancelling keeps it there too.

## What the result means

| The app says | Meaning |
|---|---|
| Firmware update installed | The ELOC reports the new version. |
| Firmware update rolled back | The ELOC still reports the old version. The new firmware was not installed, or it did not start properly and the ELOC [went back to the previous one](#automatic-rollback). |
| Firmware update failed | The ELOC refused, or the transfer broke off. The reason is shown, for example *battery too low*, *SD card not mounted*, or *recording or AI detection is active*. |
| Firmware update cancelled | You cancelled. The part already sent stays on the SD card for the next attempt. |

If you pick a file older than V1.47, the app warns that this firmware cannot be updated over Bluetooth.
Moving that device back to a newer version then needs the SD card.

If the update fails with *SHA-256 mismatch on staged file* every time you try, the file on the ELOC's
SD card is damaged. The app keeps resuming it instead of sending it again. Delete the folder
`eloc/update` on the SD card, then start the update again.

The Bluetooth commands and the transfer format behind all this are described on
[ELOC 3.0 App Interface](ELOC-3.0-App-Interface#firmware-update-over-bluetooth).

# Update from the SD card (manual update)

Works on every firmware version and needs no app, only access to the SD card.

## Steps

1. Download `elocupdate.bin` from the release. Any ELOC firmware `.bin` works if you rename it to
   `elocupdate.bin`.
2. Copy it into the folder `/eloc/update/` on the SD card. Create the folder if it is missing. The `eloc`
   folder itself is created by the ELOC the first time it starts with the card.
3. Create an empty file named `doUpdate.txt` in `/eloc/`.
   *Windows hides known file extensions by default. If it does on your PC, name the file just
   `doUpdate`, otherwise it becomes `doUpdate.txt.txt` and the ELOC ignores it.*
4. Put the card into the ELOC and switch it on, or restart it. The ELOC only looks for the trigger file
   when it is switched on or restarted, not when it wakes from duty-cycle sleep.
5. The ELOC deletes `doUpdate.txt` straight away, so each update is tried only once. It checks the file,
   then installs it: **both LEDs flash fast** until it is done, for under a minute. Do not switch the
   ELOC off or pull the card in the meantime.
6. **Done:** the status LED lights steadily for 3 seconds, then the ELOC restarts with the new firmware.
   From V1.47 on, `elocupdate.bin` is deleted from the card afterwards.
   **Refused or failed:** both LEDs flash very fast for about 2 seconds, and the ELOC carries on with
   its old firmware. `elocupdate.bin` stays on the card.

## Which files the ELOC accepts

The update is done by the firmware **already on the ELOC**, so the rules depend on that version:

- **V1.47 and newer:** any intact ELOC firmware file is accepted, newer **or older** (downgrade). The
  ELOC only checks that the file is complete and undamaged, and from V1.51 on also that it is ELOC
  firmware and not some other ESP32 program.
- **Before V1.47**, including V1.41 from `Release/V1.4`: the ELOC only installs a file whose date on the
  SD card is newer than the build date of the firmware it would replace. A freshly downloaded file
  passes. An older firmware (downgrade) is refused. There is no `result.json`, and `elocupdate.bin` stays
  on the card after a successful update.

## Checking the result (V1.47 and newer)

The ELOC writes `/eloc/update/result.json` on the SD card, for example:

```json
{"fromVersion":"ELOC-P_V1.80","toVersion":"ELOC-P_V1.81","outcome":"success","timestamp":1763380000}
```

| `outcome` | Meaning |
|---|---|
| `success` | The new firmware started properly and confirmed itself. |
| `flashed` | The new firmware was written but has not confirmed itself yet. Normally `success` follows a few seconds later. If it stays at `flashed`, either the new firmware did not start and the ELOC went back to the old one (check the version), or the ELOC's bootloader is older than V1.47 and cannot confirm (see [Automatic rollback](#automatic-rollback)). |
| `refused: invalid image` | Not an ELOC firmware file, damaged, too large, or the firmware of a different project. |
| `refused: sha256 mismatch` | The file does not match the checksum in `elocupdate.json` (see below). |
| `failed: flash error` | Writing failed. The old firmware is kept. |

`timestamp` comes from the ELOC's clock, which is often not set yet at that point in a restart. Do not
rely on it.

## Optional: checksum

For extra safety, put a file `elocupdate.json` next to `elocupdate.bin` in `/eloc/update/` containing the
file's SHA-256. The release page lists it for every file.

```json
{"sha256":"<64 hex characters>"}
```

The ELOC then refuses a file that does not match, for example a copy that got damaged on the way.
Without `elocupdate.json`, the update runs without this check. The app always writes this file itself.

# Automatic rollback

From V1.47 on, a new firmware has to prove that it starts: it confirms itself only once its start-up
has got through the SD card and the configuration as far as starting Bluetooth. If it crashes before
that, the ELOC restarts and goes back to the previous firmware by itself.

This needs a **bootloader from V1.47 or newer**. Updates from the SD card or the app never replace the
bootloader. Only [USB flashing](#initial-flashing-including-nvs) does. An ELOC with an older bootloader
installs updates the same way, but does not go back by itself if the new firmware crashes.

# Initial Flashing including NVS

(For developers, and for production of new devices.)

USB flashing writes everything, including the **NVS** partition that holds the device's identity:
serial number, hardware version and LoRaWAN keys. It is done once per new device.

> **To only update the firmware of an existing ELOC, do not use `AutoFlasher.py`.** Every run gives the
> device a new serial number and new LoRaWAN keys, which makes it a new device for TTN. Use the app, the
> SD card, or PlatformIO's **Upload** instead. Upload writes bootloader, partition table and firmware,
> and keeps the NVS and the stored configuration.

## Flash layout (16 MB)

| Offset | Size | Partition | Contents |
|---|---|---|---|
| `0x1000` | | | Bootloader |
| `0x8000` | | | Partition table (`elocPartitions.csv`) |
| `0x9000` | `0x5000` | `nvs` | Factory data and LoRaWAN keys (from `nvs.bin`), plus the LoRaWAN join counters the ELOC saves while running |
| `0xE000` | `0x2000` | `otadata` | Which of the two firmware slots boots. `AutoFlasher.py` and PlatformIO's Upload reset it to slot A. |
| `0x10000` | `0x7E0000` | `partition0` | Firmware slot A |
| `0x7F0000` | `0x7E0000` | `partition1` | Firmware slot B |
| `0xFD0000` | `0x30000` | `spiffs` | Stored configuration |

An update always goes into the slot that is not running. After each update the ELOC runs from the other
slot.

## NVS preparation (`nvs.csv`)

Every build generates `.pio/build/<env>/nvs.bin` from `nvs.csv` in the project folder
(`eloc610LowPowerPartition/`), using `tools/genNVS.py`. `AutoFlasher.py` fills in the serial and the keys
for you. The format is:

```csv
key,type,encoding,value
factory,namespace,,
hw_gen,data,u16,3
hw_rev,data,u16,7
serial,data,u32,250700246
loraKeys,namespace,,
devEUI,data,hex2bin,<16 hex characters>
appKey,data,hex2bin,<32 hex characters>
nwkKey,data,hex2bin,<32 hex characters>
```

| Key | Meaning |
|---|---|
| `hw_gen` | Hardware generation, the major board version: `3` for ELOC 3.x. Firmware for one generation does not run on another. |
| `hw_rev` | Board revision within the generation, for example `7` for ELOC 3.7. Firmware has to keep working on older revisions. |
| `serial` | Unique device number. Convention: production year and month, then a five-digit running number (`250700246` = 2025-07, device 246). `AutoFlasher.py` only counts up, so change the year/month part by hand when you start a new batch. |
| `devEUI` | LoRaWAN device ID: 8 bytes as hex, without `0x` or spaces |
| `appKey`, `nwkKey` | LoRaWAN keys: 16 bytes each as hex |

From V1.64 on, the **last five digits of the serial** give the ELOC its default name, `ELOC_00246`.
On TTN the same device is `eloc-00246`. Those five digits therefore have to be unique across all devices.

The keys are stored **unencrypted** on the device, so anyone with physical access can read them out.
Never commit `nvs.csv` or `keyfile.csv` with real values, and never make them public. More on the file
format: [README-nvs.md](https://github.com/LIFsCode/ELOC-3.0/blob/EDsteve/Patrol/eloc610LowPowerPartition/README-nvs.md).

## Flashing a new device with `AutoFlasher.py`

### Once per PC

- VS Code with PlatformIO, and the firmware project checked out (branch `EDsteve/Patrol`).
- Python with esptool, pyserial and tqdm, installed for the same Python you run the script with:
  `pip install esptool pyserial tqdm`
- `platformio` has to be on the PATH. Running the script from a PlatformIO terminal in VS Code takes care
  of that.

### Procedure

1. Connect the ELOC to the PC with the programming adapter.
2. Open a PlatformIO terminal in `eloc610LowPowerPartition/` and run `python AutoFlasher.py`.
3. If there is more than one COM port, choose the ELOC's.
4. The script counts the serial in `nvs.csv` up by one, creates a new random devEUI, appKey and nwkKey,
   and builds the `esp32dev-ei` firmware. The build also generates `nvs.bin`.
5. When it says *Please put ESP32 into download mode!*, do so (GPIO0 low while resetting). You have
   5 seconds. If your adapter's DTR/RTS lines are wired to the board, esptool does this by itself.
6. Bootloader, partition table, NVS, OTA data and firmware are written in one esptool run, so download
   mode is needed only once.
7. Only after a successful flash, the script adds a line to `keyfile.csv` (serial, device name, devEUI,
   appKey, nwkKey, hw_gen, hw_rev, time) and prints a summary.
8. Register the device on TTN with the devEUI, appKey and nwkKey from that line: see
   [Add ELOC to TTN](https://github.com/LIFsCode/ELOC-3.0/wiki/TTN-connections#add-eloc-to-ttn).

If a flash fails, its serial number is used up anyway, because `nvs.csv` was already updated. The next
run takes the next number. That leaves a gap in the numbering, never a duplicate.

### Options

| Option | Default | What it does |
|---|---|---|
| `--port COM5` | auto | COM port. Asks if there are several. |
| `--env` | `esp32dev-ei` | PlatformIO environment to build and flash |
| `--baud-rate` | `921600` | Flashing speed. Try `460800` if flashing fails. |
| `--factory-reset-config` | off | Also erase the stored configuration (`spiffs`). The ELOC then starts with the built-in defaults. |
| `--project-dir` | current folder | Folder with `nvs.csv`, `elocPartitions.csv` and `.pio/build` |

Without `--factory-reset-config`, a configuration already on the device stays, including a name set in
the app. A new device has none, so it starts with the defaults and the name `ELOC_xxxxx`.

### Re-flashing a device that has been updated before

`AutoFlasher.py` writes the firmware into slot A (`partition0`) and also resets `otadata`, so the ELOC
boots the new firmware even if an earlier update had left it on slot B.

Copies of the script from before 2026-11-17 do not reset `otadata`. A device flashed with one of those
keeps booting its **old** firmware from slot B, although it does get the new serial and keys. To fix
such a device, put it into download mode and reset the boot selection:

```bash
python -m esptool --chip esp32 --port COM5 erase_region 0xe000 0x2000
```

## Checking the result

Open the serial monitor (115200 baud) and restart the ELOC. The boot log shows the version banner and a
line like `Factory Data: Serial=250700247, HW_Gen = 3, HW_Rev = 7`. Or connect with the app: the device
appears as `ELOC_00247`.

## Writing only the NVS

To rewrite only the NVS, for example after editing `nvs.csv` by hand: build once so `nvs.bin` is
current, put the ELOC into download mode, then:

```bash
python -m esptool --chip esp32 --port COM5 --baud 921600 write_flash 0x9000 .pio/build/esp32dev-ei/nvs.bin
```

This replaces the whole NVS partition, **including the LoRaWAN join counters** (DevNonce) the ELOC had
saved. If the device keeps its devEUI and is already registered on TTN, TTN then refuses its joins with
*DevNonce too small*. Reset the used DevNonces for that device in the TTN console, as described under
[TTN troubleshooting](https://github.com/LIFsCode/ELOC-3.0/wiki/TTN-connections#troubleshooting).

`flashNVSonly.py` in the project folder does the same, but has the COM port, a Python path and the old
`esp32dev` build folder hard-coded. Edit it before use, or use the command above.

## Further reading

- [README-nvs.md](https://github.com/LIFsCode/ELOC-3.0/blob/EDsteve/Patrol/eloc610LowPowerPartition/README-nvs.md): NVS format and handling
- [README-FirmwareUpdate-From-App-Plan.md](https://github.com/LIFsCode/ELOC-3.0/blob/EDsteve/Patrol/eloc610LowPowerPartition/README-FirmwareUpdate-From-App-Plan.md): design of the Bluetooth update and of release publishing
- [[Status LEDs and Buzzer]]: LED patterns during an update
