These instructions are for the BusRaider code that resides in the following folders:
* PiSw2
* EspSw2
These are the latest versions of the BusRaider firmware for the Pi and ESP32 modules respectively.
# PiSw2
The Pi software is build using a bare-metal Raspberry Pi library called [Circle](https://github.com/rsta2/circle).

To build the Pi firmware a linux computer (instructions are for Ubuntu) or a [Windows computer running WSL2](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (again with Ubuntu) is recommended.

It is assumed that you have cloned the BusRaider repository to a folder on your computer (if using WSL2 then it is sensible to use a folder on the linux file system - e.g. ~/BusRaider) and this will be referred to as the PROJECT_ROOT_FOLDER below.

The first step is to ensure you have the build tools required. These can be installed using the following:

`sudo apt install gcc-arm-none-eabi`

Next ensure that the submodules of the git repository are updated:

`cd PROJECT_ROOT_FOLDER/PiSw2

git submodule init

git submodule update`

There is a shell script called build-flash-run.sh in the PiSw2 folder. We will use this to build the firmware:

`chmod +x ./build-flash-run.sh

chmod +x ./src/makeall

./build-flash-run.sh`

This should complete the build of the firmware.

If you provide an argument for the ./build-flash-run.sh script in the form of an IP address then the script will attempt to upload the new firmware to the Raspberry Pi over WiFi at that IP address, eg the following will attempt to upload to a BusRaider at 192.168.1.10:

`./build-flash-run.sh 192.168.1.10`
