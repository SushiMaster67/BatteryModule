# Battery Module

## Overview

This PCB is an updated version of our battery module. It uses 3 Phoenix connectors and 1 XT60 connector to combine power from up to 3 separate battery packs into a single output. There are also 2 mounting spots available for the XT60 connector depending on the setup.

The board also includes an ATMEGA328P-AU microcontroller (Arduino Uno compatible) connected to a simple resistive voltage divider. Using the built-in ADC, it measures the battery voltage to estimate the remaining charge, which can then be shown on an I²C display.

## Schematic

The board schematic in PDF is [here](./Battery_schematic.pdf.png).

## Datasheets

Here are the datasheets for the main components on the board:


* [Microcontroller ATMEGA328P-AU](https://www.mouser.pl/datasheet/2/268/Atmel_7810_Automotive_Microcontrollers_ATmega328P_-3499768.pdf)
* [Voltage Regulator L99VR035PTR](https://www.st.com/resource/en/datasheet/l99vr03.pdf)

## PCB Layout

<img src="Images/PCB-Traces.png.png" alt="PCB Traces" width="900">

## PCB Dimensions

<img src="Images/PCB-Dimensions.png.png" alt="PCB Dimensions" width="900">

## PCB 3D View

<img src="Images/PCB-Top_view.png.png" alt="PCB Top View" width="900">

<img src="Images/PCB-Bottom_view.png.png" alt="PCB Bottom View" width="900">

<img src="Images/PCB-Side_view.png.png" alt="PCB Side View" width="900">

<img src="Images/PCB-Isometric_view.png.png" alt="PCB Isometric View" width="900">

## PCB Pinouts

<img src="Images/PCB-Pinouts.png.png" alt="PCB Isometric View" width="900">

## PCB Pinouts (Top view)

### Display
| | | | |
| :---: | :---: | :---: | :---: |
| **GND** | **+5V** | **SDA** | **SCL** |

### UART
| | | | |
| :---: | :---: | :---: | :---: |
| **TX** | **RX** | **GND** | **+5V** |

### ICSP
| | | |
| :---: | :---: | :---: |
| **GND** | **MOSI** | **+5V** |
| **RESET** | **SCK** | **MISO** |

<br>

<img src="Images/PCB-Pinouts.png.png" alt="PCB Pinouts" width="700">


