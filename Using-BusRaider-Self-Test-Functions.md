BusRaider supports an Immediate Mode which uses the HDMI-connected display and USB keyboard (both connected to the Raspberry Pi Zero)  
> * To run these tests you will need to have the BusRaider fully assembled (all chips, Pi and ESP32 in place) and with the jumpers for PAGE and NMI (V2+ hardware only) installed. The CLOCK jumper can be installed but isn't needed at this stage.
> * The BusRaider will also need to be inserted into an empty Backplane PRO (or equivalent) with no other cards inserted in the backplane.
The Immediate mode supports setting the WiFi settings but here we're going to use it to test the BusRaider hardware following a build.
### Entering Immediate Mode
Pressing F2 on your USB keyboard will put the BusRaider HDMI display into Immediate Mode. If you don't see the display below (actually with an extra "Bit test" option) then check your USB keyboard is compatible - unfortunately only a small number of keyboards work with the Pi Bare Metal USPI drivers.

![Immediate Mode](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode.JPG)

Now select one of the following (do them in order if you have no clue what the problem is):

* [Board Test](Board-Test)
* [Memory Test](Memory-Test)
* [Bit Test](Bit-Test)
