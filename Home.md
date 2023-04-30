# ELOC 3.0 Low power wildlife audio recorder
Welcome to the ELOC-3.0 Firmware wiki!

## About
https://wildlifebug.com/


## Hardware Description
A still unfinished documentation can be found [here](https://docs.google.com/document/d/1mOAnZIaeHaykN-4KjotSNLCEofvVJ_0nnXB2vbMB-fk/edit?usp=sharing)

## Bluetooth App Interface


The ELOC is capable of connecting to a Bluetooth device using a serial compatible classic bluetooth interaface (SPP).

### Command list

| Command | Parameters | Description | Response |
| ------------- | ------------- | ------------- | ------------- |
| \_setClk\_  | _\<T\>__\<SYNC\>____\<TIMESTAMP\>  | sets the time to the given timestamp. <br> \<T\>: 'G' for Google, etc, <br> \<SYNC\>: Time (m) since last time sync <br>\<TIMESTAMP\>: timestamp |
| setGPS  | TBD | TBD | TBD |
| \_record\_ | NONE | Starts recording with the current settings |
| \#settings | ?? | Unknonw, TBD | TBD |
| #settings#bton  |   |Keeps bluetooth ON while recording ||
|  #settings#btoff |   | Turns BT OFF while recording||
|  #settings#ELOCtestsetname|   | Changes the device name to "ELOCtest"||
|  #settings#AnalogXXsettype |   |Changes microphone type to "AnalogXX"||
|  #settings#14setgain |   |Sets gain to 14 (LOW); 11 = HIGH||
|  #settings#16000#60#river |   |Sets Sample rate to 16000, rec time per file to 60 sec and file header to "river"||
|  #settings#update |   |Looks for an update.bin file in the \update folder of SD card||
|  #settings#vcal |   |Calculates the Voltage offset based on 3,18V input||

### Metadata

| Field | Description | Format |Questions |
| ------------- | -------------| -------------| ------------- |
|  0 | Device Name (BT Name) |Eloc25 | |
|  1 | Firmware Version | RC_23_May_22| |
|  2 | Voltage + Battery Level |3.35 v # FULL | |
|  3 | File Header |River | |
|  4 | Timestamp | |Not sure if epoch or readable format |
|  5 | Total Recording time |0.34 h | |
|  6 | Session Recording time | 0.04 h| |
|  7 | Recording state (0/1) |1 | |
|  8 | BT during Recording ("on"/"off") |on | |
|  9 | Sample Rate |10000 | |
| 10 | Seconds per file | 60| |
| 11 | free space (GB) |119.04 | |
| 12 | Microphone Model  |ICS-43434 | |
| 13 | Mic bit shift|11|? (this seems to be some kind of gain... why not use gain?)  |
| 14 | GPS location in Plus Codes | 6PQVGWJJ| |
| 15 | Location Accuracy in m |2.0 m | |
| 16 | Session Identifier for each recording |ELOC25_1669817909814 | |
