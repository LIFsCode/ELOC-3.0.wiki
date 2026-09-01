# ELOC 3.0 Low power wildlife audio recorder
Welcome to the ELOC-3.0 Firmware wiki!

## About
https://wildlifebug.com/

## Hardware Description
A still unfinished documentation can be found [here](https://docs.google.com/document/d/1mOAnZIaeHaykN-4KjotSNLCEofvVJ_0nnXB2vbMB-fk/edit?usp=sharing)

### Schematics and PCBs ELOC:
* ELOC 3.5: [Schematic](https://github.com/user-attachments/files/17898766/Schematic_EL-OC_2024-11-25.pdf) - [PCB](https://github.com/user-attachments/files/18077232/PCB_ELOC-3.5_After-changing-parts_2024-12-10.pdf)
  * Changes to 3.3:
    * R24 changed to 100K to lower the max charge voltage (LiFePo) from 3.6 to 3.5V
    * J1 pinheader. RST and DTR got dedicated pins. 
    * U10 and most LEDs changed to a similar component due to shortage
* ELOC 3.3: [Schematic](https://github.com/LIFsCode/ELOC-3.0/files/13625126/Schematic_EL.OC_2023-11-17.pdf)
* ELOC 3.2: [Schematic](https://github.com/LIFsCode/ELOC-3.0/files/13625120/Schematic_EL.OC_2023-09-02.pdf) - [PCB](https://github.com/user-attachments/files/18077254/PCB_ELOC-3.2_Eds-playground_2024-12-10.pdf)


* ELOC 3.0: [Schematic](https://github.com/LIFsCode/ELOC-3.0/files/13625124/Schematic_ELOC.3.00.-.With.DPDT_2023-03-19.pdf)

### Schematics LoRa Module:
* [LoRa Module 0.3](https://github.com/user-attachments/files/17866413/LoRa_Module_Schematics.pdf)
* LoRa Module 0.2 - The only difference to 0.3 is the GND cut out next to the the SMA adapter



## Bluetooth App Interface


The ELOC is capable of connecting to a Bluetooth device using a serial compatible classic bluetooth interaface (SPP).

By default it is configured, to enable BT on startup. It will automatically shut down bluetooth if unconnected for a certain amount of time (default 60s). It can be reenabled (configureable) by knocking on the ELOC.

[[ELOC 3.0 command API|ELOC 3.0 App Interface]]

The ELOC App is available on [Google Playstore](https://play.google.com/store/apps/details?id=de.eloc.eloc_control_panel_2)


## Intruder Detection (anti-theft)

The ELOC can notice that it is being handled or taken down, sound a siren, and report its own GPS
position over LoRa so a team can follow where it is being taken.

[[Intruder Detection]]


## LoRa Signal Survey (coverage mapper)

Walk or drive a route and find out where a gateway can actually hear an ELOC — before you commit to a
deployment site. The device maps coverage as it goes, beeps the signal strength on demand, and leaves
a KML/GPX on the SD card that opens in Locus Map or Avenza.

[[LoRa Signal Survey]]
