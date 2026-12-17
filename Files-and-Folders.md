# File Names and Folders

## Initial Setup
- **ELOC Boot-Up**: Upon booting the ELOC with an SD card inserted, a folder named `eloc` is automatically created in the root of the SD card.

![SD_root](https://github.com/LIFsCode/ELOC-3.0/assets/25384076/1164e3a5-a862-4ce6-9adc-0e75b42b05ec)

## SessionID - Session Folder
- **Initiation**: Press the *Recording/Detecting* button to start a session. This action:
  - Generates a unique **SessionID**.
  - Creates a new folder on the SD card in the `eloc` folder, named after the SessionID.
- **New Sessions**: Each new session gets a different SessionID and a corresponding new folder.
- **Composition**: The SessionID consists of the *Timestamp* (in Unix format) when the recording session starts.
  - **Example:** `1702641306844`
  - **Structure:** Timestamp (1702641306844) in epoch format, indicating the start time of the recording session.

Add picture of folder here

## File Names
Files from each session are stored in the folder corresponding to the SessionID.

### Sound Recordings
- **Example**: `Grid28_1702641306844_2022-07-17_08-41-52.wav`
- **Structure**: FileHeader_SessionID_TimeStamp
  - **FileHeader**: Settable in `Settings -> File Header`.
  - **SessionID**: See above.
  - **TimeStamp**: Represents the time the file was created on the SD card.
  - **Special Case**: If the FileHeader is "not_set," the filename becomes `SessionID_Timestamp.wav`.

### List of Detected Events
If detecting is enabled, each session has one CSV file of detections in its session folder. A row is added for every analysis window in which a target sound scores above the detection threshold. Windows below the threshold are not written, so the file only appears with the session's first detection. With duty cycle on, every awake period of the session adds to the same file.
- **Name**: `EI-results-ID-<project id>-DEPLOY-VER-<deploy version>.csv` for an Edge Impulse model, for example `EI-results-ID-737522-DEPLOY-VER-14.csv`. A model from ELOC Model Training (TFLite Micro build) writes `EI-results-TFLM-<model job id>.csv`.
- **Header line**: the file starts with two empty lines, then a line naming the columns. The label columns are in the model's order, background (or other) first:
  ```
  Hour:Min:Sec Day, Month Date Year ,background ,chainsaw
  ```
- **Rows**: the device's time and date (the date contains a comma, so it takes two columns), then one score from 0 to 1 per label, in the same order as the header:
  ```
  05:12:01 Fri, Apr 24 2026 , 0.03, 0.97
  ```
- **Firmware before V1.88**: with duty cycle on, the file often has **no header line**. This happened when the session's first detection came after the first sleep. The scores are still in the model's label order, so take the label names from the model: for the chainsaw model `EI-results-ID-737522-DEPLOY-VER-14.csv` that is `background, chainsaw`.

### Meta Data
Two files are automatically generated with each SessionID in the same folder. These contain settings and status information like Sample Rate, Battery State, Location, etc.
- **elocStatus**:  [Link to elocStatus example]
- **elocConfig**: [Link to elocConfig example]

Add picture of files here

### Log Files
- **Enable Logs**: In `Settings -> Advanced Settings -> [Option]`.
- **Storage**: A folder named `log` is created at the root of the SD card.
- **Structure**: Log files are stored in this folder, split into multiple files. `eloc.log` is the current one. When it reaches `logConfig.maxFileSize` it becomes `eloc.log1`, older files move up one number, and the oldest is deleted once there are `logConfig.maxFiles` of them.
- **AI detection in the log** (from V1.88): the log no longer has lines for every analysis window (timings and the score of every label). Instead one line sums them up every 10 minutes while detection runs, when it stops, and before each duty-cycle sleep:
  ```
  AI summary: 30 s, windows=27, hits=1, max chainsaw=0.97
  ```
  That is the time covered, the windows analysed, the windows above the detection threshold, and the highest score of each target label (one `max` per label). Every detection above the threshold still gets its own `Detection above threshold` line. With the per-window lines gone, the log reaches back over a whole deployment; on older firmware a unit detecting around the clock kept only the last few days.
- **File dates**: The ELOC has no battery-backed clock. After a power-on or a restart (not after waking from deep sleep) it counts from the firmware build date until the GPS gets a fix or the app connects, so a log file can carry that date:
  - From V1.86, a log file created during that time gets its created date corrected once the clock is set. Its modified date follows by itself.
  - If the clock never gets set, for example the device is switched off again before it has a GPS fix, the file keeps the build date. The first log line of that boot then says `clock not set yet`.
  - In a country with daylight saving, a Windows PC shows files with a summer date one hour later in winter, and winter dates one hour earlier in summer. FAT and exFAT store no time zone, so this is only how Windows displays them.
- **`eloc.log.damaged1`** (from V1.86): if `eloc.log` can no longer be written because the filesystem on the card is damaged, the ELOC moves it to this name and starts a new `eloc.log`. Windows may report the old file as corrupted. Run a disk check on the card when you can (`chkdsk D: /f` on Windows, with the card's drive letter), then delete the file.
- **Firmware before V1.86, exFAT cards**: going into deep sleep could damage `eloc.log`, and logging then stopped without any message while recording carried on. If the newest log is older than your newest recordings and Windows calls `eloc.log` corrupted, this is what happened. Update the firmware, run the disk check above, and delete or rename the file.

![Screenshot 2023-12-19 114446](https://github.com/LIFsCode/ELOC-3.0/assets/25384076/bd1f5f20-aafd-4e5e-b319-aa1295e1b2d7)

### Microphone tests
- **Folder**: `mictest` at the root of the SD card (V1.81+), written by the [microphone self-test](ELOC-3.0-App-Interface#microphone-self-test) unless it runs with `save=0`.
- **Example**: `ELOC_00247_20261117_165730.wav` and `ELOC_00247_20261117_165730.json`
- **Structure**: DeviceName_Date_Time. When a second run confirms a finding, it adds `ELOC_00247_20261117_165730_run2.wav` and `.json`.
- **WAV**: the raw 24-bit microphone samples before the gain (`MicVolume2_pwr`), so it sounds quieter than a recording.
- **JSON**: the `getMicTest` result plus an `analysis` section (test parameters, the time of every buzzer switch, the run number), so the WAV can be analysed again on a PC.

# Load Configs from SD card
The ELOC will check at boot for the file eloctest.txt and will boot with the settings found in eloctest.txt. You can use the content from elocConfig.json and copy it into the eloctest.txt
