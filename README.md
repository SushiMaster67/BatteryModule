# Battery Module

## Overview

This PCB is an updated version of our battery module. It uses 3 Phoenix connectors and 1 XT60 connector to combine power from up to 3 separate battery packs into a single output. There are also 2 mounting spots available for the XT60 connector depending on the setup.

The board also includes an ATMEGA328P-AU microcontroller (Arduino Uno compatible) connected to a simple resistive voltage divider. Using the built-in ADC, it measures the battery voltage to estimate the remaining charge, which can then be shown on an I²C display.

## Schematic

The board schematic in PDF is [here](./Battery_schematic.pdf.png).

## Datasheets

Here are the datasheets for the main components on the board:


* [Microcontroller ATMEGA328P-AU](https://ww1.microchip.com/downloads/en/DeviceDoc/ATmega48A-PA-88A-PA-168A-PA-328-P-DS-DS40002061A.pdf)
* [Voltage Regulator L99VR035PTR](https://www.st.com/resource/en/datasheet/l99vr03.pdf)

## PCB Layout

![PCB Layout](Images/PCB_traces.png)
