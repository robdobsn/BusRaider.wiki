BusRaider supports an Immediate Mode which uses an HDMI-connected display and USB keyboard (both connected to the Raspberry Pi Zero)  
> * To run these tests you will need to have the BusRaider fully assembled (all chips, Pi and ESP32 in place) and with the jumpers for PAGE and NMI (V2+ hardware only) installed. The CLOCK jumper can be installed but isn't needed at this stage.
> * The BusRaider will also need to be inserted into an empty Backplane PRO (or equivalent) with no other cards inserted in the backplane.
The Immediate mode supports setting the WiFi settings but here we're going to use it to test the BusRaider hardware following a build.
# Entering Immediate Mode
Pressing F2 on your USB keyboard will put the BusRaider HDMI display into Immediate Mode. If you don't see the display below then check your USB keyboard is compatible - unfortunately only a small number of keyboards work with the Pi Bare Metal USPI drivers.
![Immediate Mode](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode.JPG)
# Starting the test
Press t and then enter to start the board test.
![Board Test](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode%20Board%20Test%20Start.JPG)  
At this point you need to make sure that there is nothing connected into the backplane other than BusRaider.
Once you are happy that nothing else is connected, press y to confirm and continue.
# Testing BUSACK isn't held low
The first test (which has already happened) involves the BUSACK line on the bus (this may sometimes be written BUSAK but it is the same line).  
If all is ok up to this point you will see this message:  
![Place BUSACK jumper](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode%20Board%20Test%20BUSACK%20Place%20Jumper.JPG)  
But you will be notified at this point if there is a problem with the BUSACK line reading low by this message  
![BUSACK Reads Low](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode%20Board%20Test%20BUSACK%20Held%20Low.JPG)  
So if you see the failure message now is the time to re-inspect the board and check around Q4 (V2.1) and Q5 (earlier versions) on the PCB for shorts. If you have a multi-meter then test for continuity between the middle pin of the transistor (FET Q4 or Q5) and the bus pin marked BUSACK on the backplane, then check there is no short to other pins on the FET.
# Testing BUSACK isn't held high
Next we test the same line to make sure it isn't held high. But this time we need the help of a jumper wire which should be placed as shown below:  
![BUSACK Jumper to GND](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Board%20Test%20Jumper%20BUSACK%20to%20GND.jpg)  
If this succeeds then you should see:  
![BUSACK is OK](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode%20Board%20Test%20BUSACK%20OK.JPG)  
But if there is a problem you will see something like this:  
![BUSACK Reads High](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode%20Board%20Test%20BUSACK%20Held%20High.JPG)  
Check around Q4 (V2.1) and Q5 (earlier versions) for shorts. If you have a multi-meter then test for continuity between the middle pin of the transistor (FET Q4 or Q5) and the bus pin marked BUSACK on the backplane, then check there is no short to other pins on the FET.
# Testing RESET and other pins on the bus
At this point we know that BUSACK is operating correctly so we are going to use it to test the operation of other pins such as RESET, INT, NMI, MREQ, RD, WR and IORQ.  
Follow the instructions on the HDMI display carefully and move the jumper wire around as instructed to connect BUSACK to the various other bus pins in turn.  
For each pin note whether the test is successful and follow the on-screen instructions to guide your troubleshooting.
