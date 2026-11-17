# ELOC 3.0 command API

**PRELIMINARY: Subject to change!**

## Connection & initial Identification

Upon connect the ELOC device sends a single identification message: 

* `"{"device": <device identifier>,  "cmdVersion" : <cmdVersion>}\r\n"`<br>
* e.g. `{"device": "ELOC 3.0",  "cmdVersion" : 1}\r\n`<br>
Where the parameters have this meaning:
* "device": HW version and type of the device
* "cmdVersion": version of the interface API, will be incremented every time a new command is added or existing commands get modified

**Besides the initial identification message, the ELOC device never sends any data except as a response for a command.**

## Command structure
Every command has to follow this scheme:

`<command>#<key1>=<parameter1>#<key2>=<parameter2>[#<keyN>=<parameterN>...]\n`

All commmands are terminated with '\n'. No '\n' is allowed within the command or any parameters.
The command is separated from the parameters by an '#'. No '#' is allowed within the command or any parameters.<br>
Every parameter is formed as a key/value pair. The order of parameters does not matter. Every parameter is identified by its unique key. 
Multiple parameters are separated by an '#'. <br>
**Important**: No '#' is allowed within the command or any parameters. No '=' is allowed within the command or any parameters.

All commands are answered by the device (see below). The next command must not be issued before the response to the prvious command is received.
 
### Limitations
Max. Bluetooth packet size: Not more than **512 Byte** must be sent momentarily. Commands may be split across multiple 512 byte packages. Due to limitations in the BluetoothSerial library after every 512 Bytes a 1 second delay is necessary

max. Command length (incl. arguments): **2048 Byte**

These limits apply to commands. The binary frames of a [firmware update](#firmware-update-over-bluetooth)
bypass the command buffer and carry up to 8 KB each.


## Device response
All commands have a response in the following format in json syntax:

`{"ecode" : <ECODE>, "error" : <ERROR_MSG>, "cmd" : <CMD>, "payload" :<RESPONSE>}\r\n<EOT>`

with:
* `<ECODE>`: Error code in decimal format:  0: No error, any non 0 code will indicate an error
* `<ERROR_MSG>`: error message as string (can be ignored if `<ECODE>` == 0
* `<CMD>`: the command which triggered this response
* `<RESPONSE>`: response to command as json object or empty
* `<EOT>`: 0x04: End of transmission code

The device will respond to every command with the above format, even if no response is required.

**TODO**: define a timeout for a response

### Special responses

#### Enum

Enums are always provided as tuple in the JSON response:<br>
`{"enumVariableName" : {`
  `"val" : 1234,`
  `"state" : "STATE_NAME"`
`}}`

* "val": integer representation of the enum state. This uniquely identifies the state. **This must not be changed anless updating the BT interface version.**
* "state": string representation of the state. For documentation & debugging purposes used only. This may be changed as needed, the BT App should only rely on the integer value.


### example for responses

**Valid command**:<br>
e.g. `getStatus`<br>
Reponse
```
{"ecode" : 0, "cmd" : "getStatus", "payload" : {
  "battery": {
    "type": "no Battery",
    "state": "Full",
    "SoC[%]": 0,
    "voltage[V]": 0.186493337
  },
  "session": {
    "identifier": "",
    "recordingState": "0",
    "recordingTime[h]": "0.00"
  },
  "device": {
    "firmware": "ELOC_V0.1",
    "timeStamp": "0.01",
    "totalRecordingTime[h]": "0.00",
    "SdCardFreeSpace[GB]": "704.55"
  }
}}<EOT>
```

**invalid command**<br>
e.g. `getMeMoney`<br>
Response<br>
`{"ecode" : 261, "cmd" : "getMeMoney", "payload" : "ESP_ERR_NOT_FOUND"}<EOT>`

## List of available commands and responses

~~Strikethrough~~ commands are deprecated. Redifinition open to be defined

| Command | Parameters | Description | Response |
| ------------- | ------------- | ------------- | ------------- |
| setTime | \<time\> | Sends the current time from phone to ELOC as JSON: setTime#time={"seconds":1351824120, "ms" : 42, "timezone" : 6} | JSON |
| setRecordMode| \<mode\>| Enable/disable recording. If used without arguments, current mode is toggled(on/off). Otherwise set recording to specified mode, e.g. setRecordMode#mode=recordOff_DetectOn <br>Available modes:<br>* recordOff_detectOff<br> * recordOn_detectOff<br> * ${\color{blue}recordOnEvent}$<br> * ${\color{blue}recordOn_DetectOn}$<br> * ${\color{blue}recordOff_DetectOn}$<br> Modes marked in ${\color{blue}blue}$ are with AI Detection enabled | JSON |
| getConfig | NONE | read the current device configuration.<br>From V1.80, if the device is out of memory the response has a non-zero `ecode` and an empty string as payload. Before V1.80 it could answer `ecode` 0 with an empty `{}` payload, or with a reply that is not valid JSON. Treat both as "no config" and ask again. | JSON |
| setConfig | JSON | update the current device configuration. <br>A subset of the full config may be written ans is merged to the existing one.<br> ${\color{red}Config \space changes \space \space are \space only \space allowed \space when \space the \space ELOC \space is \space idle.}$<br> ${\color{red}No \space config \space changes \space are \space allowed \space during \space recording \space or \space detection}$<br>From V1.80, if the config cannot be stored (for example out of memory), the response has a non-zero `ecode` and the stored file is left as it was. The new values still apply until the next reboot. | NONE |
| getStatus | NONE | read the current device status | JSON |
| getHelp| NONE | Print all available command and their help as JSON | JSON |
| setSurveyMode | \<mode\> | Start/stop the LoRa signal survey (coverage mapper). Without arguments the current mode is toggled. `setSurveyMode#mode=on` / `#mode=off`. The choice is persisted, so an enabled survey resumes after a reboot. Requires a joined LoRaWAN session and a mounted SD card. Stopping writes the KML/GPX. See [[LoRa Signal Survey]]. | JSON |
| getSurveyStatus | NONE | Live survey state as JSON: `active`, `sf`, `level` (0–5), `marginDb` (−1 = no reading yet), `gwCnt`, `samples`, `elapsedS`, uplinks/downlinks used against the daily budget, `minDistanceM` / `minIntervalS` in force, and the session CSV path. | JSON |
| getLinkCheck | NONE | "Measure here": ask the network how well it heard this transmission, outside the normal schedule. **Returns as soon as the check is scheduled** — it takes 6–7 seconds to complete, and blocking that long would drop the Bluetooth connection. The device beeps the answer and it appears in the next `getSurveyStatus`. Uses one of the daily downlinks. Requires a running survey. | JSON |
| setSurveyExport | \<file\> (optional) | Regenerate `.kml` and `.gpx` from a survey CSV, for Locus Map / Avenza. Runs automatically when a session stops; use this to redo it, or to convert an older session that ended on a flat battery: `setSurveyExport#file=/sdcard/survey/ELOC_00123_20260901_071500.csv`. Without `file` it converts the current/most recent session, and refuses while a survey is still running. | JSON |
| reboot | NONE | Restart the ELOC device. The command response is sent first, then the device restarts ~1 second later (so the Bluetooth response reaches the app before the connection drops). Used by the app after changing a setting that only takes effect at boot (e.g. microphone sample rate, `bluetoothEnableAtStart`, `loraRegion`). | JSON |
| setFwUpdateBegin | \<meta\> | Start or resume a firmware transfer (V1.47+). `meta` is JSON with the file's `size` and `sha256`, e.g. `setFwUpdateBegin#meta={"size":1966080,"sha256":"<64 hex>","chunkSize":4096}`. Refused while recording or AI is on, without an SD card, on a low battery, or when the file is larger than the firmware slot. On success the link switches to binary frames. See [Firmware update over Bluetooth](#firmware-update-over-bluetooth). | JSON |
| getFwUpdateStatus | NONE | What is staged on the SD card: `state` (`idle` / `staged` / `error`), `bytesReceived`, `expectedSize`, `sha256`, plus `error` after a failed attempt. Also correct after a reconnect or a restart. | JSON |
| setFwUpdateAbort | \<discard\> (optional) | Cancel a stopped transfer. What was received stays on the SD card for a later resume, unless `setFwUpdateAbort#discard=true`. | JSON |
| setFwUpdateApply | NONE | Check the staged file (size, SHA-256, image header, project name), then restart about 1.5 s later and install it. | JSON |

# Firmware update over Bluetooth

From V1.47 the app can send new firmware over the normal Bluetooth connection. The ELOC stores the
file on its SD card. When you apply it, the ELOC restarts, and the same updater that handles a
[manual SD card update](Firmware-Update-&-Initial-Flashing-with-NVS#update-from-the-sd-card-manual-update)
installs it into the spare firmware slot. How to do this from the app, and what the LEDs and results
mean, is on [[Firmware Update & Initial Flashing with NVS]]. This section is for anyone writing their
own client.

## Before you start

`getStatus` → `device` says whether the ELOC can be updated this way and what to send:

| Field | Meaning |
|---|---|
| `fwUpdateProto` | `1` = the protocol below. Missing = firmware older than V1.47, which can only be updated from the SD card. |
| `buildVariant` | `"ei"` for a build with AI detection (Edge Impulse or TFLite Micro), `"no-ai"` without. Send a file of the same kind. |
| `otaSlotSize` | The largest file the ELOC accepts, in bytes. |
| `firmware` | The running version. Compare it after the update. |

`setFwUpdateBegin` also checks:

- recording and AI detection are stopped,
- the SD card is mounted and has the rest of the file plus 1 MB free,
- the battery is at least 3.1 V (LiFePO₄) or 3.5 V (LiPo). A device without a battery is not checked.

## Sequence

1. `setFwUpdateBegin#meta={...}`. The response payload is, for example,
   `{"resumeOffset":0,"chunkSize":4096,"state":"receiving"}`.
2. If `state` is `receiving`, the link is now in binary mode. Send the file from byte `resumeOffset` on,
   in [frames](#binary-frames), each one only after the previous one was acknowledged.
3. The acknowledgement of the last frame has `state` `staged`. The link is back to normal commands.
4. `setFwUpdateApply`. After an `ecode` 0 response, the ELOC restarts about 1.5 s later, installs the
   file while both LEDs flash fast, and restarts again into the new firmware.
5. Reconnect and read `getStatus` → `device.firmware`. If it still shows the old version, the update
   failed or was [rolled back](Firmware-Update-&-Initial-Flashing-with-NVS#automatic-rollback). The app
   waits 10 s before it reconnects and then keeps trying for up to 150 s.

### `meta` for `setFwUpdateBegin`

| Key | Required | Meaning |
|---|---|---|
| `size` | yes | File size in bytes. |
| `sha256` | yes | SHA-256 of the whole file, 64 hex characters. |
| `chunkSize` | no | Payload bytes per frame. Default 4096, limited to 512–8192. Use the `chunkSize` from the response, which is the size the ELOC actually uses. |
| `version`, `variant` | no | Stored with the transfer for the device log. The ELOC checks the version in the file itself. |

If the ELOC refuses, `ecode` is not 0 and `error` holds the reason, which the app shows as it is:

- `recording or AI detection is active - stop it first`
- `SD card not mounted`
- `battery too low for update (3.02 V < 3.1 V LiFePo)`
- `image larger than OTA slot`
- `not enough free space on SD card`
- `transfer already in progress`
- `out of memory for transfer buffers`
- `invalid meta JSON`, `meta is missing 'size'`, `meta 'sha256' must be 64 hex chars`

### Resuming

What has been received stays on the SD card in `/sdcard/eloc/update/elocupdate.bin`, with `size` and
`sha256` in `transfer.json` beside it. It survives a disconnect, a cancel and a restart.

A new `setFwUpdateBegin` with the **same** `size` and `sha256` continues: `resumeOffset` is the number
of bytes already there. Send the file from that byte on, with `seq` starting at 0 again. A different
file starts over and replaces the old one.

If the file is already complete, for example because the last acknowledgement was lost, V1.51 and newer
answer with `state` `staged` and stay in command mode, so go straight to `setFwUpdateApply`. V1.47 to
V1.50 switch to binary mode anyway. Send them the end-of-stream frame (`len` 0), whose acknowledgement
says `staged`.

## Binary frames

In binary mode the ELOC does not read commands. Everything it receives is frame data, until one of
these ends it:

- the file is complete,
- an end-of-stream frame arrives,
- a frame is rejected,
- Bluetooth disconnects,
- nothing arrives for 30 s.

In the last two cases no acknowledgement is sent. Every byte of a frame is in little-endian order:

| Bytes | Field | Meaning |
|---|---|---|
| 2 | `seq` | 0 for the first frame after each `setFwUpdateBegin`, then +1 per frame |
| 2 | `len` | Payload length, 1 to `chunkSize`. 0 = end of stream. |
| `len` | payload | The next bytes of the file |
| 4 | `crc32` | CRC-32 over `seq`, `len` and payload: the common IEEE CRC, the same as zlib's `crc32` and Java's `java.util.zip.CRC32` |

- **Stop and wait.** Send one frame, then wait for its acknowledgement before sending the next. The ELOC
  has room for one frame only.
- **Lost acknowledgement.** Send the same frame again with the same `seq`. The ELOC acknowledges it
  again without writing it twice.
- **Pause or cancel.** Send a frame with `len` 0 (header and CRC only). The ELOC acknowledges it, keeps
  what it has and goes back to command mode. The app then sends `setFwUpdateAbort`, which keeps the
  partial file for a resume. Add `#discard=true` to delete it.

Each frame is answered in the same envelope as a command response:

`{"id":-1,"cmd":"fwFrame","ecode":0,"payload":{"seq":12,"received":53248,"state":"receiving"}}\r\n<EOT>`

- `seq`: the frame this answers.
- `received`: bytes on the SD card so far, including those from an earlier attempt.
- `state`: one of
  - `receiving`: send the next frame.
  - `staged`: the file is complete and the link is back in command mode.
  - `idle`: the answer to an end-of-stream frame before the file was complete. The link is back in command mode.
  - `error`: see below.

A non-zero `ecode` means the frame was rejected and the link is back in command mode. Everything up
to the last good frame stays on the SD card, so the next `setFwUpdateBegin` resumes from there.

| `ecode` | Cause |
|---|---|
| 265 (`ESP_ERR_INVALID_CRC`) | CRC does not match |
| 259 (`ESP_ERR_INVALID_STATE`) | Unexpected `seq` |
| 260 (`ESP_ERR_INVALID_SIZE`) | More bytes than `size`, or a frame longer than `chunkSize` |
| -1 (`ESP_FAIL`) | Writing to the SD card failed |

## `setFwUpdateApply`

Apply only reads what is on the SD card, so it also works in a later session, after a reconnect or a
restart. Before restarting it checks that the file:

- is complete,
- matches `sha256`,
- is an ESP32 firmware image that fits the spare slot,
- has the project name `idf-wav-sdcard` (or `ELOC`).

Then it writes `elocupdate.json` and the trigger file `doUpdate.txt`, answers
`"applying - device will restart and flash the update"` and restarts. The outcome of the installation
is written to `/sdcard/eloc/update/result.json` (see
[Checking the result](Firmware-Update-&-Initial-Flashing-with-NVS#checking-the-result-v147-and-newer)).
It cannot be read over Bluetooth. Compare the version instead.

If it refuses, `error` is one of:

- `transfer still in progress`
- `no staged transfer metadata found`
- `staged file incomplete (<x> of <y> bytes)`
- `SHA-256 mismatch on staged file`
- the reason the image check failed, e.g. `not an ESP32 app image (bad magic)` or
  `image belongs to project '…', this device runs '…'`

After a SHA-256 mismatch, send `setFwUpdateAbort#discard=true` before you try again. Otherwise
`setFwUpdateBegin` finds the same complete file, reports it `staged`, and the next apply fails the same
way.

# ELOC Battery Calibration

## General Calibration info

The voltage measurement of the ELOC can be calibrated using 1 or more calibration points. The internal algorithm uses these calibration points to get a 2-point interpolation in between 2 points. If only 1 point is present than only a offset compensation is performed, otherwise a offset and gain correction. No extrapolation is poerformed, e.g. if all calibration points are higher than the actual voltage, only the next calibration point is used for offset compensation, but no gain is corrected.

## Calibration commands

| Command | Parameters | Description | Response |
| ------------- | ------------- | ------------- | ------------- |
| setBattery| mode| Following options are allowed:<br> * add: add an entry to the calibration set<br> * clear: clear the current calibration set | JSON |
| setBattery| cal| the calibration entry to add (only useable with mode=add<br>Format: {"\<esp meas voltage\>\" : \<real voltage\>}<br> e.g. {"3.0":3.1} | JSON |
| getBattery| mode| Following options are allowed:<br> * cal: returns the full calibration data list as JSON<br> * raw: returns the averaged uncalibrated raw value read from the battery pin as voltage | JSON |

Example: <br>
`setBattery#mode=add#cal={"3.0":3.1}`

`getBattery#mode=cal`
Response:
`{"ecode" : 0, "error" : "ESP_OK", "cmd" : "getBattery", "payload" : {`
  `"3.32": 3.29`
`}}`
 
`getBattery#mode=raw`
Response:
`{"ecode" : 0, "error" : "ESP_OK", "cmd" : "getBattery", "payload" : 3.34}`



## Calibration process

1. Start the ELOC in idle mode
2. Measure the voltage on the battery connector. Make sure it is stable
3. Read the raw voltage from the ELOC using `getBattery#mode=raw`
4. Validate that the read raw voltage is in reasonable range
5. Add an entry to the calibration list: `setBattery#mode=add#cal={"X.X":Y.Y}`where X.X is the ELOC measured raw voltage (4) and Y.Y is the actual voltage (2)
6. Optional: Repeat steps 2-5 with different voltages to get better overall results.
