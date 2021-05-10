These instructions are for rebuilding the BusRaider Raspberry Pi code that resides in the following folder:
* PiSw

To build the Pi firmware a linux computer (instructions are for Ubuntu) or a [Windows computer running WSL2](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (again with Ubuntu) is recommended.

```
git clone --recurse-submodules https://github.com/robdobsn/BusRaider.git
```

It is assumed that you have cloned the BusRaider repository to a folder on your computer (if using WSL2 then it is sensible to use a folder on the linux file system - e.g. ~/BusRaider) and this will be referred to as the PROJECT_ROOT_FOLDER below.



The first step is to ensure you have the build tools required:

- [The CMake build system](https://cmake.org/install/)
- [The GNU ARM toolchain](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)
- [The Git program](https://git-scm.com/)

These can be installed using the following:

```
sudo apt install cmake
sudo apt install gcc-arm-none-eabi
sudo apt install git-all
```

Next ensure that the submodules of the git repository are updated:

```
cd PROJECT_ROOT_FOLDER/PiSw
git submodule init
git submodule update
```

There is a shell script called build.sh in the PiSw folder. We will use this to build the firmware:

```
cd PROJECT_ROOT_FOLDER
chmod +x ./build.sh
./build.sh
```

This should complete the build of the firmware and the file kernel.img should be updated in the bin folder.

Now to get the new program onto the Pi:
- Disconnect the power to the BusRaider and remove the MicroSD card from the Pi Zero (W).
- If this is the first time you have used the SD card then please follow the instructions to get the base files onto the SD card (hint: copy the files in the bin folder to the SD card).
- Place this MicroSD card into a reader on your computer and copy the new bin/kernel.img file over the one on the MicroSD card. 
- Reinsert the card and power up.

