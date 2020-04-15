### Testing Individual Bits of the Bus

As above - start by entering Immediate mode using the F2 key on a USB keyboard connected to the Pi

Next press b and then enter - this enters the bit test mode

You will first be asked to make sure no other cards are in the backplane and to connect up a meter, logic analyzer or bus monitor. Mainly the test goes one bit at a time on the address bus and then moves to the same patterns on the data bus. A test meter is ok but you will need to check all the address and data bus lines at least at the early stages and then, if using a meter, check each of the lines around the line that is supposed to be high. If you can be bothered to attach logic analyzer probes to the full bus it will probably pay-off and you can then leave them attached for other tests - like the memory test - if you want to

Press y once you are ready to start

The first test is to set the address bus to all zeroes. Check all the bus lines of the address bus (the data bus will still be floating at this stage so its values are meaningless).

Press the SPACE bar after each test (ESC or q will quit). The pattern of bits set and the bus being tested are shown at each stage. Check that you see the intended pattern.

If at any stage you see a problem then visually inspect the board. Pull up the board PCB on EasyEDA 2. You can use the Design Manager (on the left-hand vertical menu bar) and select Nets - then select the line you have a problem with (e.g. A4) and it will show you the trace on the PCB for that line. You can then investigate the surrounding pins on all the chips and headers that line connects to. Use a meter in continuity mode to check for shorts / bridges.

Once this test is completed you can be reasonably sure the address and data buses work in the outward direction.
