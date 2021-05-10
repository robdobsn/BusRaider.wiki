These instructions are for rebuilding the ESP32 firmware that resides in the folder:
* EspSw

To build the ESP32 firmware a linux computer (instructions are for Ubuntu) or a Windows computer running WSL2 (again with Ubuntu) is recommended.

It is assumed that you have cloned the BusRaider repository to a folder on your computer (if using WSL2 then it is sensible to use a folder on the linux file system - e.g. ~/BusRaider) and this will be referred to as the PROJECT_ROOT_FOLDER below.

```
git clone --recurse-submodules https://github.com/robdobsn/BusRaider.git
```

The ESP32 firmware is contained in the folder EspSw/BusRaiderESP32 in the GitHub repository. To build and run this code you will need the following:

- [Visual Studio Code](https://code.visualstudio.com/) – referred to sometimes as VSCode
- PlatformIO - this can be installed from VSCode by clicking the Extensions icon in the left-hand column (it looks like four squares with one offset to the top right) and searching for PlatformIO - more details at [https://platformio.org/](https://platformio.org/)
- Espressif 32 Platform - in the Home Page of PlatformIO (click the house icon in the bottom-left toolbar to get the PlatformIO Home Page) select Platforms and search for Espressif 32 then install it
- [The Git program](https://git-scm.com/)

To build the firmware:
- Connect the ESP32 board (blue board) with a Micro-USB cable to your computer - it should appear as a serial port and this will be automatically found by PlatformIO if it is the only serial port connected (if it isn't the only serial port then find the serial port name - using device manager on windows or ls /dev/tty* on linux - then uncomment the line upload_port = xxx in the platformio.ini file and add your serial port in the place of xxx)
- Open the folder EspSw/BusRaiderEsp32 in Visual Studio Code (the PlatformIO home page will probably launch). You should see folders lib and src and the file main.cpp in the project explorer panel. If you don’t you have probably opened a folder one up or down in the tree.
- Click the forward-arrow in the bottom-left toolbar of VS Code (there should be a tick-mark to the left of this icon).

This should build the BusRaiderESP32 project and flash the firmware to the ESP32 and you should see something like this in VSCode.

```
CONFIGURATION: https://docs.platformio.org/page/boards/espressif32/featheresp32.html
PLATFORM: Espressif 32 1.11.1 > Adafruit ESP32 Feather
HARDWARE: ESP32 240MHz, 320KB RAM, 4MB Flash
DEBUG: Current (esp-prog) External (esp-prog, iot-bus-jtag, jlink, minimodule, olimex-arm-usb-ocd, olimex-arm-usb-ocd-h, olimex-arm-usb-tiny-h, olimex-jtag-tiny, tumpa)
PACKAGES: toolchain-xtensa32 2.50200.80 (5.2.0), framework-arduinoespressif32 2.10004.191002 (1.0.4), tool-esptoolpy 1.20600.0 (2.6.0)
LDF: Library Dependency Finder -> http://bit.ly/configure-pio-ldf
LDF Modes: Finder ~ chain, Compatibility ~ soft
Found 58 compatible libraries
Scanning dependencies...
Dependency Graph
………
……… LOTS OF OUTPUT
………
Building in release mode
Retrieving maximum program size .pio\build\featheresp32\firmware.elf
Checking size .pio\build\featheresp32\firmware.elf
Advanced Memory Usage is available via "PlatformIO Home > Project Inspect"
RAM:   [===       ]  27.9% (used 91372 bytes from 327680 bytes)
Flash: [========= ]  93.2% (used 1336726 bytes from 1433600 bytes)
```

