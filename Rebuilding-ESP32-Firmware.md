These instructions are for rebuilding the ESP32 firmware that resides in the folder:
* EspSw2

To build the ESP32 firmware a linux computer (instructions are for Ubuntu) or a Windows computer running WSL2 (again with Ubuntu) is recommended.

It is assumed that you have cloned the BusRaider repository to a folder on your computer (if using WSL2 then it is sensible to use a folder on the linux file system - e.g. ~/BusRaider) and this will be referred to as the PROJECT_ROOT_FOLDER below.

Rebuilding the ESP32 Firmware requires the ESP-IDF from Espressif and the following explains how to do this for linux or WSL2.

## Pre-requisites

The first step is to install pre-requisites:

```
sudo apt-get install python3 python3-pip python3-setuptoolssudo git wget flex bison gperf cmake ninja-build ccache libffi-dev libssl-dev dfu-util
```

## Selecting the Right Python

The next step with a new Ubuntu 20.04 install is to ensure that Python 3 is the default python. Espressif’s way to do this is as follows:

```
update-alternatives --install /usr/bin/python python /usr/bin/python3 10
```

## Downloading the IDF

Next step is to download the IDF

```
mkdir -p ~/esp
cd ~/esp
git clone --recursive https://github.com/espressif/esp-idf.git
```

## Select the Right Version of IDF
 
Currently the firmware is built for V4.0.1 of the IDF:

```
cd ~/esp/esp-idf
git fetch
git checkout v4.0.1
git submodule update --init --recursive
```

## Install the IDF Tools

The final step in the installation is to install the IDF tools:

```
cd ~/esp/esp-idf
./install.sh
```

## Using ESP IDF to Build the Firmware

The following assumes that you are using WSL2 and that the Windows COM port that the ESP32 module is connected to (you must plug in a micro-USB cable to the module) is COM5.

```
cd PROJECT_ROOT_FOLDER 
chmod +x ./build-flash-monitor.sh
./build-flash-monitor COM5
```

And also note that if you did the cloning from GitHub or editing in a Windows command prompt or VSCode local (as opposed to remote using WSL2) then the line-endings of files are most-probably going to be Windows style – CRLF and these will need changing (in VSCode this can be done by opening the file and clicking CRLF in the bottom bar of the editor window – then changing to LF and saving).

## Additional Resources

[ESP IDF Getting Started](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#get-started-get-esp-idf)
[ESP IDF Version Selection](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/versions.html)