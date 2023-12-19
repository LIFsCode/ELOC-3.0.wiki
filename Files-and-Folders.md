# File Names and Folders

## Initial Setup
- **ELOC Boot-Up**: Upon booting up the ELOC with an SD card inserted, a folder named `eloc` is automatically created in the root of the SD card.


## SessionID - Session Folder
- **Initiation**: Press the *Recording/Detecting* button to start a session. This action:
  - Generates a unique **SessionID**.
  - Creates a new folder on the SD card in the `eloc` folder, named after the SessionID.
- **New Sessions**: Each new session gets a different SessionID and a corresponding new folder.
- **Composition**: The SessionID is a combination of the *Device Name* and the *Timestamp* (in Unix format) when the recording session starts.
  - **Example:** `ELOC81702641306844`
  - **Structure:** Device Name (ELOC8) and Timestamp (1702641306844)
    - **Device name:** 
      - Unique for each ELOC.
      - Can be modified in `Settings -> Advanced Settings -> Change Device Name`.
    - **Timestamp** _(Recording Started)_:
      - In epoch format, indicating the start time of the recording session.

## File Names
Files from each session are stored in the folder corresponding to the session ID.

### Sound Recordings
- **Example**: `Grid28_ELOC81702641306844_2022-07-17_08-41-52.wav`
- **Structure**: FileHeader_SessionID_TimeStamp
  - **FileHeader**: Settable in `Settings -> File header`.
  - **SessionID**: See above
  - **TimeStamp**: Represents the time the file was created on the SD card. 

### List of Detected Events
If detecting is enabled. A list with all detected events with timestamps is stored in a CSV(?) file.
- **Example**: `Grid28_ELOC81702641306844_2022-07-17_08-41-52.??`
- **Structure**: Same as Sound Recordings

### Meta Data
Two files are automatically generated with each SessionID in the same folder. Containing settings and status information like Sample Rate, Battery State, Location, etc.
- **elocStatus**:  [Link to elocStatus example]
- **elocConfig**: [Link to elocConfig example]

### Log Files
- **Enable Logs**: In `Settings -> Advanced Settings -> [Option]`.
- **Storage**: A folder named `log` is created at the root of the SD card.
- **Structure**: Log files are stored in this folder, split into multiple files.
