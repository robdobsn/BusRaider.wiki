Running a ZX Spectrum display emulation involves selecting the machine from the drop-down and you should see something like:

![ZXSpectrum guff](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20ZX%20Spectrum%20Guff.jpg)

Then find the Spectrum 48K ROM binary - I found one here: [Spectrum 48K ROM](http://www.shadowmagic.org.uk/spectrum/roms.html) - and drag to the file system. Then run and you should see:

![Spectrum 48K](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20ZX%20Spectrum%2048K%20ROM.jpg)

When running a program in this way the program is placed directly into memory using the BUSRQ/BUSACK mechanism and execution is performed by inserting a small "starter" program into the video buffer if the program doesn't start from the Z80's reset vector address - i.e. 0.

Some games work well including Manic Miner:

![Manic Opening](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20ZX%20Spectrum%20Manic%20Miner%20Opening%20Screen.jpg)

![Manic Cavern](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20ZX%20Spectrum%20Manic%20Miner%20Central%20Cavern.jpg)

