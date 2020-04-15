### Testing Memory

As before - start by entering Immediate mode using the F2 key on a USB keyboard connected to the Pi

Next press m and then enter - this enters the memory mode

![Memory Test Starting](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/Diagnostics%20Memory%20Test1.JPG)

You will first be asked check that the Z80 and memory are installed and that the Z80 has a CLOCK.

You will then be asked if you want to restart the Z80, it is optional and generally better to reset it manually. If you see a warning about not receiving BUSACK in time then just reset the Z80 manually and start the test again, then select no to reset the Z80.

Then, for each block of 16K of memory a test will be offered - starting with the block at 0x4000 - 0x7fff

Select y or n to test each block.

In the example below I chose to test the top two blocks as I had a paged RAM card in place with RomWBW running and ROM in the lower 16K.

![Memory Test Results](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/Diagnostics%20Memory%20Test2.JPG)

Once this test is completed you can be reasonably sure the memory you tested is working ok and this also does a good test of the address, data and some control bus lines.
