If the ESP32 has been previously programmed with BusRaider software it is quite simple to update the firmware over-the-air using a WiFi connection.
> * This method will not work if the Flash partition layout of the ESP32 has changed. Sometimes the partition layout has to be changed (it was changed between releases 2.0.16 and 2.0.32 for instance due to ESP32 compiler updates)  
> * The ESP32 must already be connected to a WiFi network for this method to work  
> * This method uses the curl program which is distributed with Linux and is now part of Windows too  
> * Make a note of the IP address of your BusRaider - this is shown in the HDMI display at the top-right of the window. If you don't have an HDMI display connected then you can see the IP address in the ESP32 Diagnostics Log. This is referred to below as "busraiderip"
# Download the ESP32 firmware
[Downloaded a BusRaider release](https://github.com/robdobsn/PiBusRaider/wiki/Downloading-the-Latest-Firmware).
# Steps to program
Open a terminal or command-prompt and change the current folder to the one containing the firmware.bin file that you downloaded from the releases page on github.  
Then enter the following:  
`curl -F "data=@firmware.bin" http://busraiderip/espFirmwareUpdate`  
_Where busraiderip is the IP address of your BusRaider_
