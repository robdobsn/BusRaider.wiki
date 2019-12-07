At this point the status display on the HDMI monitor might look like this:  
![BusRaider Initial Status Display (on HDMI monitor)](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Testing%20Pi%20Stand%20Alone.JPG)  

> If you have a USB keyboard attached then you should see a different message saying that the USB keyboard has been found ok.

The next thing to do is to get the BusRaider onto your WiFi network and there are two ways to do this:  
* The simplest is to use a USB keyboard and HDMI display connected to the Raspberry Pi Zero. 
* Another method is to plug a micro USB cable into the ESP32 micro USB connector and then use a terminal program like TeraTerm or Screen (with 152000, N, 8, 1 serial settings)

If you are using the USB keyboard on the Pi then press F2 to enter “Immediate Mode”. You should see confirmation on the HDMI display.

In either case you then enter (with either the USB keyboard or in the terminal emulator) your WiFi network SSID and password together with an optional “hostname” as follows:  

`w/YOURSSID/YOURPASSWORD/YOURHOSTNAME`  

Where:  

* w starts the command to set up the wireless network  
* / is used as a separator between the parameters to the command  
* YOURSSID is the SSID of your network (doesn’t have to be all caps I’ve just done that for effect)  
* YOURPASSWORD is the password to your network. At present this assumes the network is secure.  
* YOURHOSTNAME is the hostname you want the BusRaider to appear as on your network. So that, for instance, if you chose the hostname busraider then when you are using the chrome browser (although maybe not other browsers) you can type just busraider into the address bar and see the Web UI for the BusRaider appear.

For example you may enter:

`w/MyWifi/mypassword/busraider`

After you have entered this command, wait a short time and you should see the HDMI display update with the IP address that
the BusRaider’s ESP32 has been assigned by your network. See the screen shot in the previous section under WiFi 
IP: on the right-side status panel. If this doesn’t happen then you could check the output on the terminal emulator
connected via the FTDI cable (if you have one) or just try again in case you entered an incorrect ssid or password.
Note that the WiFi support doesn’t work with all network security schemes (Enterprise security isn’t supported for
instance) and there may be issues with spaces or other odd characters in the password or SSID.