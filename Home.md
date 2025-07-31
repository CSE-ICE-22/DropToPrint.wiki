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




