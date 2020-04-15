At this point the status display on the HDMI monitor might look like this:  
![BusRaider Initial Status Display (on HDMI monitor)](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Status%20WiFi%20Not%20Connected.JPG)  

> If you don't have a USB keyboard attached to the Pi Zero then you will see a different message saying that the USB keyboard has not been found.

The next thing to do is to get the BusRaider onto your WiFi network and there are two ways to do this:  
* The simplest is to use a USB keyboard and HDMI display connected to the Raspberry Pi Zero. 
* Another method is to plug a micro USB cable into the ESP32 micro USB connector and then use a serial terminal emulator

# Setting WiFi Using Immediate Mode

If you are using the USB keyboard on the Pi then press F2 to enter “Immediate Mode”. You should see confirmation on the HDMI display.

![BusRaider Initial Status Display (on HDMI monitor)](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Status%20Immediate%20Mode%20for%20WiFi%20Setup.JPG)

# Setting WiFi using a Terminal Emulator

First connect at micro-USB cable to the ESP32 and to your computer. Then run a serial terminal emulator program on your computer.

On windows there are a variety of serial terminal emulators and I would recommend TeraTerm but many others will work fin. For linux/mac the screen utility can be used.

The serial settings to use are 152000, N, 8, 1

# Common to Both Methods

In either case you then enter (with either the USB keyboard or in the terminal emulator) your WiFi network SSID and password together with an optional “hostname” as follows:  

`w/YOURSSID/YOURPASSWORD/YOURHOSTNAME`  

Where:  

* w starts the command to set up the wireless network  
* / is used as a separator between the parameters to the command  
* YOURSSID is the SSID of your network (doesn’t have to be all caps I’ve just done that for effect)  
* YOURPASSWORD is the password to your network. At present this assumes the network is secure.  
* YOURHOSTNAME is the hostname you want the BusRaider to appear as on your network (this may be useful with the Chrome browser for instance).

For example you may enter:

`w/MyWifi/mypassword/busraider`

After you have entered this command, wait a short time and you should see the HDMI display update with the IP address that
the BusRaider’s ESP32 has been assigned by your network.  

![BusRaider Initial Status Display (on HDMI monitor)](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Status%20WiFi%20Ok.JPG)

If you still see "WiFi not Connected" then you should first just try again in case you entered an incorrect ssid or password. If you still can't connect then you will need to follow the alternative method using a micro USB cable connected to the ESP32 and terminal emulator software. This method allows you to see all the diagnostic messages sent by the ESP32 as it tries to connect.  

> Note that the WiFi support doesn’t work with all network security schemes (Enterprise security isn’t supported for
> instance) and there may be issues with spaces or other odd characters in the password or SSID.