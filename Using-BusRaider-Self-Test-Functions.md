BusRaider supports an Immediate Mode which uses the HDMI-connected display and USB keyboard (both connected to the Raspberry Pi Zero)  
> * To run these tests you will need to have the BusRaider fully assembled (all chips, Pi and ESP32 in place) and with the jumpers for PAGE and NMI (V2+ hardware only) installed. The CLOCK jumper can be installed but isn't needed at this stage.
> * The BusRaider will also need to be inserted into an empty Backplane PRO (or equivalent) with no other cards inserted in the backplane.
The Immediate mode supports setting the WiFi settings but here we're going to use it to test the BusRaider hardware following a build.
### Entering Immediate Mode
Pressing F2 on your USB keyboard will put the BusRaider HDMI display into Immediate Mode. If you don't see the display below (actually with an extra "Bit test" option) then check your USB keyboard is compatible - unfortunately only a small number of keyboards work with the Pi Bare Metal USPI drivers.

![Immediate Mode](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode.JPG)

### Starting the test
Press t and then enter to start the board test.

![Board Test](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode%20Board%20Test%20Start.JPG)  

At this point you need to make sure that there is nothing connected into the backplane other than BusRaider.
Once you are happy that nothing else is connected, press y to confirm and continue.

### Testing BUSACK isn't held low
The first test (which has already happened) involves the BUSACK line on the bus (this may sometimes be written BUSAK but it is the same line).  
If all is ok up to this point you will see this message:  

![Place BUSACK jumper](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode%20Board%20Test%20BUSACK%20Place%20Jumper.JPG)  

But you will be notified at this point if there is a problem with the BUSACK line reading low by this message  

![BUSACK Reads Low](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode%20Board%20Test%20BUSACK%20Held%20Low.JPG)  

So if you see the failure message now is the time to re-inspect the board and check around Q4 (V2.2+) and Q5 (earlier versions) on the PCB for shorts. If you have a multi-meter then test for continuity between the middle pin of the transistor (FET Q4 or Q5) and the bus pin marked BUSACK on the backplane, then check there is no short to other pins on the FET.

### Testing BUSACK isn't held high
Next we test the same line to make sure it isn't held high. But this time we need the help of a jumper wire which should be placed as shown below:  

![BUSACK Jumper to GND](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Board%20Test%20Jumper%20BUSACK%20to%20GND.jpg)  

If this succeeds then you should see:  

![BUSACK is OK](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode%20Board%20Test%20BUSACK%20OK.JPG)  

But if there is a problem you will see something like this:  

![BUSACK Reads High](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20Immediate%20Mode%20Board%20Test%20BUSACK%20Held%20High.JPG)  

Check around Q4 (V2.2+) and Q5 (earlier versions) for shorts. If you have a multi-meter then test for continuity between the middle pin of the transistor (FET Q4 or Q5) and the bus pin marked BUSACK on the backplane, then check there is no short to other pins on the FET.

### Testing RESET and other pins on the bus

At this point we know that BUSACK is operating correctly so we are going to use it to test the operation of other pins such as RESET, INT, NMI, MREQ, RD, WR and IORQ.  
Follow the instructions on the HDMI display carefully and move the jumper wire around as instructed to connect BUSACK to the various other bus pins in turn.  

For each pin note whether the test is successful and follow the on-screen instructions to guide your troubleshooting.

### Testing Individual Bits of the Bus

As above - start by entering Immediate mode using the F2 key on a USB keyboard connected to the Pi

Next press b and then enter - this enters the bit test mode

You will first be asked to make sure no other cards are in the backplane and to connect up a meter, logic analyzer or bus monitor. Mainly the test goes one bit at a time on the address bus and then moves to the same patterns on the data bus. A test meter is ok but you will need to check all the address and data bus lines at least at the early stages and then, if using a meter, check each of the lines around the line that is supposed to be high. If you can be bothered to attach logic analyzer probes to the full bus it will probably pay-off and you can then leave them attached for other tests - like the memory test - if you want to

Press y once you are ready to start

The first test is to set the address bus to all zeroes. Check all the bus lines of the address bus (the data bus will still be floating at this stage so its values are meaningless).

Press the SPACE bar after each test (ESC or q will quit). The pattern of bits set and the bus being tested are shown at each stage. Check that you see the intended pattern.

If at any stage you see a problem then visually inspect the board. Pull up the board PCB on EasyEDA 2. You can use the Design Manager (on the left-hand vertical menu bar) and select Nets - then select the line you have a problem with (e.g. A4) and it will show you the trace on the PCB for that line. You can then investigate the surrounding pins on all the chips and headers that line connects to. Use a meter in continuity mode to check for shorts / bridges.

Once this test is completed you can be reasonably sure the address and data buses work in the outward direction.
