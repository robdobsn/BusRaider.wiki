BusRaider uses a Raspberry Pi Zero which requires an SD Card (supplied in the kit) to be inserted before use. Please note that the Pi Zero does not run Raspbian or other Linux operating system. Only program the SD card with the files specified in the link below.
## Programming and inserting the SD Card
In the kit the SD card is pre-programmed but it is a good idea to download and install the latest BusRaider programs for the Pi as described in the [Updating the Pi and ESP32 Firmware](Updating-the-Pi-and-ESP32-Firmware) section.
Then insert the SD card into the SD card slot on the Pi Zero
## Connecting the Pi
* Connect an HDMI cable to the Pi and attach to an HDMI monitor
* Connect a USB keyboard to the Pi USB connector (not the PWR connector)
* Connect the Pi PWR connector to a micro-USB cable that can supply over 1A
## Pi Display when functioning normally
On the HDMI display you should see something like the following in the top-right corner:
![BusRaider Initial Status Display (on HDMI monitor)](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Testing%20Pi%20Stand%20Alone.JPG)  
This indicates that the Pi is working. The red text indicates that the ESP32 and keyboard cannot be found and that is to be expected.