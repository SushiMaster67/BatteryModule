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

## How to program the board?

Since the board lacks a USB port, it must be programmed via ICSP. This means it does not require a bootloader.

1. Use an Arduino Uno as the programmer. Connect it to your computer and open the Arduino IDE. Go to **Tools > Board** and select **Arduino Uno**. Also set the correct **Port**.
2. From **File > Examples > 11.ArduinoISP**, open and upload the **ArduinoISP** sketch to the Uno.
3. Select **Tools > Programmer > Arduino as ISP**.
4. Use jumper wires to connect the ICSP headers of the Arduino Uno and the Battery Module.

> [!WARNING]
> Refer to the pinout above! The ICSP header on the Battery Module is not identical to the one on the Uno. Also, connect the **RESET** pin of the Battery Module to **pin 10** of the Arduino Uno.

5. With the Battery Module connected via ICSP, you can upload your code.

> [!WARNING]
> Do not use the regular **Upload** button. Instead, go to **Sketch > Upload Using Programmer** (or use `Ctrl+Shift+U`).



