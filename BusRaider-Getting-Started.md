Once you have built and tested your BusRaider you are ready to set up an initial configuration of hardware.  
# Simple Initial Configuration
A simple set-up is recommended to start with such as a PRO backplane with:  
* BusRaider  
* 1MB Linear/Paged RAM/ROM **_or_** 64K RAM **_or_** 512K RAM 512K ROM boards  
* Z80 _**or**_ Z180 processor  

Please make sure you have read the [Prerequisites](BusRaider-Prerequisites) and have chosen boards which are compatible with the BusRaider.  
You will generally want to have the following jumpers in place on the BusRaider:  
* CLOCK  
* PAGE  
* NMI  

Double-check to make sure each board is inserted correctly.  
# Powering Up
Connect everything up including a USB keyboard and HDMI monitor to the Pi and power up.  
Assuming all is well you should see an HDMI output with a target computer display (which may be blank or contain random data) in a large section to the left of the screen and a status display on the top right.  
> A keyboard should be found if plugged into the Pi USB connector (not the one marked PWR)
> The WiFi IP area will not show an IP address until WiFi has been set-up
> The ESP32 version will be shown if the ESP32 is connected correctly. If you see “Not Connected!” beside
ESP32 Version then go back to the board tests.
