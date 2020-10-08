These instructions are for rebuilding the ESP32 firmware that resides in the folder:
* EspSw2

Rebuilding the ESP32 Firmware requires the ESP-IDF from Espressif and the following explains how to do this for linux / WSL2. So 

# Pre-requisites
First step is to install pre-requisites:

sudo apt-get install python3 python3-pip python3-setuptoolssudo git wget flex bison gperf cmake ninja-build ccache libffi-dev libssl-dev dfu-util
Selecting the Right Python
The next step with a new Ubuntu 20.04 install is to ensure that Python 3 is the default python. Espressif’s way to do this is as follows:

update-alternatives --install /usr/bin/python python /usr/bin/python3 10
Downloading the IDF
Next step is to download the IDF

mkdir -p ~/esp
cd ~/esp
git clone --recursive https://github.com/espressif/esp-idf.git
Now Select the Version of IDF
For instance to select V4.0.1 of the IDF:

cd ~/esp/esp-idf
git fetch
git checkout v4.0.1
git submodule update --init --recursive
Install the IDF Tools
The final step in the installation is to install the IDF tools:

cd ~/esp/esp-idf
./install.sh
Using ESP IDF to Build a Project
Assuming that you have a project cloned from GitHub or similar then you will need to change directory to the root folder of that project and then run the following:

cd YOUR-PROJECT-ROOT
. $HOME/esp/esp-idf/export.sh
idf.py build
The export.sh script sets the environment variables so that the IDF tools can be found.

There are many other idf.py commands that can be used and these are documented:

https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#step-8-build-the-project

In some of my projects I place a shell script in the root of the project to simplify the build process. This may require editing to work with the locations of your IDF but should work in standard cases. In many cases the script needs to be made executable before use:

chmod +x ./build-flash-monitor.sh
And also note that if you did the cloning from GitHub or editing in a Windows command prompt or VSCode local (as opposed to remote using WSL2) then the line-endings of files are most-probably going to be Windows style – CRLF and these will need changing (in VSCode this can be done by opening the file and clicking CRLF in the bottom bar of the editor window – then changing to LF and saving).

Resources
https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#get-started-get-esp-idf

https://docs.espressif.com/projects/esp-idf/en/latest/esp32/versions.html