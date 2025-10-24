# Update procedure from SD card (Manual Update)
Quick guide on how to update the firmware of ELOC devices without the App. It involves an automated process initiated by specific files on an SD card.

## Preparation

### Step 1: Prepare the Files
- **Firmware Binary**: 
   - Obtain the new Firmware file (from [wildlifebug.com](https://wildlifebug.com/downloads/) or from the latest [release](https://github.com/LIFsCode/ELOC-3.0/releases))
   - Rename it to `elocupdate.bin`
   - Copy it to `/eloc/update` on your SD card
- **Trigger File**: 
   - Create an empty text-file named `doUpdate.txt` in the `/eloc` folder _(On most Windows 10/11 machines. You must not use ".txt". Only write "doUpdate"._

### Step 2: Initiate Update
- Insert the SD with the new firmware into the ELOC
- Power on or restart the ELOC.
- The device automatically detects `doUpdate.txt` and starts updating with `elocupdate.bin`.
- After a few seconds both LEDs keep flashing till the update is completed (approx <1 minute)
- Do not remove the SD card or power off the device during the update.

### Step 3: Confirm Update
- After completion, the device restarts with the new firmware.
- Successful updates removes the `doUpdate.txt` automatically.

**BE AWARE:** The firmware update only works if the **build-date** of the new firmware is newer than the already installed firmware.

# Automatic Firmware Update from APP (not implemented yet)

This process is automated in The [ELOC APP](https://play.google.com/store/apps/details?id=de.eloc.eloc_control_panel_2) which routinely searches for new firmware versions. After detecting a newer version, it automatically downloads it to the phone. This ensures that your ELOC device always runs the most up-to-date software.

## How it works


- The ELOC App checks for new firmware versions every time the app starts.
- When a newer version is available, it automatically downloads the firmware to your phone.
- A popup notification will inform you about the new firmware version and ask for permission to install
- After receiving your consent it transfers the firmware to the ELOC device via Bluetooth and starts the update.
- This process may take several minutes. It's important to wait until the ELOC device reboots, signaling the completion of the update.

Refer to the section "Status LEDs" for more details on LED indications during the update process.

# Initial Flashing including NVS
(Only interested for developers)

## NVS preparation
An `nvs.bin` file is generated with each build using data from the `nvs.csv` file (this file must be in the project root). For ELOC 3.2, the `nvs.csv` file should contain the following data:
```csv
key,type,encoding,value 
factory,JLCPCB,,  
hw_gen,data,u16,3  
hw_rev,data,u16,2  
serial,data,u32,2401000027 
loraKeys,namespace,,  
devEUI,data,hex2bin,70B3D57ED0062B25  
appKey,file,hex2bin,LoraWAN_appKey.hex  
nwkKey,file,hex2bin,LoraWAN_nwkKey.hex  
```
* **Factory:** Name of the assembly service, in this case, JLCPCB
* **hw_gen:** Hardware version number (3)
* **hw_rev:** Hardware revision number (2)
* **serial:** Date of production (Year and Month) + DeviceNumber (24 01 000027)
* **devEUI:** Unique Device ID for LoRa (70B3D57ED0062B25)
* **appKey:** Unique ID for LoRa encryption (1A7CFA017A21044BE7DBC8AD1F6EE41A)
* **nwkKey:** Unique ID for LoRa encryption (A5B47FA26747251A409AA1A967A35AA5)

More info can be found in the [readme](https://github.com/LIFsCode/ELOC-3.0/blob/LIFsCode/LoraWAN/eloc610LowPowerPartition/README-nvs.md)

## How to flash Firmware and NVS
There are two files in the root folder. `Autoflasher.py` and `flashNVSonly.py`.#

The `Autoflasher.py` will automatically:
1. increment the serial number in `NVS.csv`
1. generate devEUI, appKey, nwkKey and add it to nvs.csv
1. logs all generated numbers to keyfile.csv (Do not make public!)
1. build the project (firmware.bin and nvs.bin)
1. flashes both bin files to the ELOC

In case the nvs.bin failed to flash. You can use `flashNVSonly.py` to flash only the nvs.bin.

**Procedure:**
1. Open VScode and open a terminal
1. Check if esptool is installed (run `esptool`)
1. Put the ESP32 into flashing mode (download mode).
1. Run the script by entering ` python3 ./Autoflasher.py `in your terminal.
1. The script reads the `nvs.csv` file and increments the serial number automatically.
1. It then builds the project, generating both nvs.bin and firmware.bin.
1. The `firmware.bin` is flashed first.
1. After the `firmware.bin` is flashed, you must put the ESP32 back into flashing mode and hit `enter`.
1. The `nvs.bin` gets flashed. After this, the process is complete.

Additional info can be found [here](https://github.com/LIFsCode/ELOC-3.0/issues/37#issue-1988185264), [here](https://github.com/LIFsCode/ELOC-3.0/blob/LIFsCode/LoraWAN/eloc610LowPowerPartition/README-nvs.md) and in the [readme](https://github.com/LIFsCode/ELOC-3.0/blob/8cc4b9949c1cb9bd53aed99f9485e725fab7dcb0/eloc610LowPowerPartition/readme.txt#L21C1-L21C1).

