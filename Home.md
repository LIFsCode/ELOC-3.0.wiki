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