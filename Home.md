Welcome to the DropToPrint wiki!

A lot of the entry-level 3d printers lack WiFi feature. With this device, I'm trying to give a solution for it. 

## Let's see how the SD card works
![Sin-t-tulo-1](https://github.com/user-attachments/assets/14216d82-946e-4532-9c8d-70bac2dd47cf)


Storage Type:
SD cards use NAND flash memory to store data, which retains information even without power.

File System:
Most SD cards are formatted with FAT16 or FAT32, which is recognized by microcontrollers and operating systems.

Interface Modes:

SPI Mode: Used by microcontrollers (like ESP32, Arduino). Slower, but simpler and widely supported.

SDIO Mode: Faster native interface used by smartphones or cameras.
ESP32 supports both, but libraries like Arduino SD.h use SPI.

Communication Protocol (SPI Mode):

The microcontroller (ESP32) acts as the SPI master.

It sends commands and reads/writes data blocks (typically 512 bytes) over the SPI bus (MOSI, MISO, SCK, CS).<html>


## Serial Communication
<img width="300" height="300" alt="Ender_3_V3_SE_img6" src="https://github.com/user-attachments/assets/d029ddc4-9d26-4f39-b9d9-3f7ccdffd612" />
<img width="300" height="300" alt="Ender_3_V3_SE_img6" src="https://github.com/user-attachments/assets/3c8747a2-9d19-47ba-9412-6a6bfe2b858a" />


### Actions with printer

1. Basics of Serial Communication
    Interface: USB (usually connects as a virtual COM port), or TTL UART (via TX/RX pins)

    Baud rate: Common default is 115200

    Protocol: Plain-text ASCII commands (usually G-code)

2. Sending Commands
    You send G-code commands over the serial port (e.g., G28 for homing, G1 X10 Y10 for moving).

    Each command is typically followed by a newline (\n or \r\n).

The printer parses the command and executes it.

### Risks of Sending All at Once Without Waiting
Buffer Overflow: Most printers have small input buffers (~128–256 bytes).

Command Loss: If the printer's buffer is full, it may ignore or misinterpret commands.

Print Failure: Skipped steps or misprints.

### Command Flow (Handshake Mechanism)

    [PC/ESP32]  -->  G1 X10 Y10 F3000   -->  [Printer]
    [Printer]   -->          ok          -->  [PC/ESP32]





## Architecture

## Hardware
![Untitled](https://github.com/user-attachments/assets/0078db0c-b68e-4650-90fd-0224516cabc6)

## Software
![Software architecture'](https://github.com/user-attachments/assets/bfe06581-c613-4bfb-9530-dc20362de610)

## Device Power

### Option 01
My first thought was to get power from the type-c port of the printer, but figured out that it does not provide power it's just for the data communication. I tested it out and confirmed that it can't be used. Because it has only 2.4V and not helpful for powering up a esp.


### Option 02
Then I cheked for the SD card slot, it has a 3.3V power line connected. But its not good to drawing the power from the mainboard and only a limited current it can provide. Just gave it a try because if it works it's very easy to install the device on the printer.

I was lazy to disassemble the printer so I used this method to tap in to 3V3 and ground lines of the SD card slot. 

<img width="500" height="500" alt="Ender_3_V3_SE_img6" src="https://github.com/user-attachments/assets/a48a340c-9457-48b3-8405-4023f25c6cfa" />

It gives 3.3V, 


<img width="500" height="500" alt="Ender_3_V3_SE_img6" src="https://github.com/user-attachments/assets/9e5cf4d3-6efe-4fe9-b07d-b7e56a7cddc2" />


Then before connecting the ESP directly to the printer, I checked the current it consumes when it's idle to avoid any damage.

<img width="500" height="500" alt="Ender_3_V3_SE_img6" src="https://github.com/user-attachments/assets/6240bef2-2d4a-45c7-b9b1-77b09256828b" />

It was showing only 30mA so I tested it connecting to the printer. with the multimeter connected to the power line series to cpture the current.

<img width="500" height="500" alt="Ender_3_V3_SE_img6" src="https://github.com/user-attachments/assets/a48a340c-9457-48b3-8405-4023f25c6cfa" />

<img width="500" height="500" alt="Ender_3_V3_SE_img6" src="https://github.com/user-attachments/assets/52063a31-91a0-44c7-b9e5-041e0c7c0be3" />

But the current limits at 30mA and ESP does not get enough current to operate. so the second option is net doable.


## Option 03
This is to supply the required power to the device externally. Andthis sould be convinient for the users as well
