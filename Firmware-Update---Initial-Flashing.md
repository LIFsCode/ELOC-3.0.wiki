# Update procedure from SD card (Manual Update)
Quick guide on how to update the firmware of ELOC devices without the App. It involves an automated process initiated by specific files on an SD card.

## Preparation

### Step 1: Prepare the Files
- **Firmware Binary**: 
   - Obtain the new Firmware file (from [wildlifebug.com](https://wildlifebug.com/downloads/) or from the latest [release](https://github.com/LIFsCode/ELOC-3.0/releases))
   - Rename it to `elocupdate.bin`
   - Copy it to `/eloc/update` on your SD card
- **Trigger File**: [ELOC App](https://play.google.com/store/apps/details?id=de.eloc.eloc_control_panel_2)
   - Create an empty file named `doUpdate.txt` in the `/eloc` folder

### Step 2: Initiate Update
- Power on or restart the ELOC.
- The device automatically detects `doUpdate.txt` and starts updating with `elocupdate.bin`.
- Do not remove the SD card or power off the device during the update.

### Step 3: Confirm Update
- After completion, the device restarts with the new firmware.
- Successful updates remove `doUpdate.txt`.

Ensure firmware compatibility with your ELOC device version.

# Automatic Firmware Update from APP (not implemented yet)

This process is automated in The [ELOC APP](https://play.google.com/store/apps/details?id=de.eloc.eloc_control_panel_2) which routinely searches for new firmware versions. After detecting a newer version, it automatically downloads it to the phone. This ensures that your ELOC device always runs the most up-to-date software.

## How it works


- The ELOC App checks for new firmware versions every time the app starts.
- When a newer version is available, it automatically downloads the firmware to your phone.
- A popup notification will inform you about the new firmware version and ask for permission to install
- After receiving your consent it transfers the firmware to the ELOC device via Bluetooth and starts the update.
- This process may take several minutes. It's important to wait until the ELOC device reboots, signaling the completion of the update.

Refer to the section "Status LEDs" for more details on LED indications during the update process.


