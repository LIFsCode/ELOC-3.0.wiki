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
