The BusRaider is designed to plug into an RC2014 (PRO) Retro-Computer (https://rc2014.co.uk/) and
works with the following:
# Backplanes
• [Steve Cousins RC2014 Modular Backplane(s)](https://www.tindie.com/products/tindiescx/modularbackplane-boards-for-rc2014/) **RECOMMENDED** - these are the preferred option because they have an
extension slot which enables the bus to be expanded.  
• [RC2014 original backplane pro](https://rc2014.co.uk/modules/backplane-pro/)  
If you are not using a conventional backplane then the BusRaider will require the following pins of the bus are connected to ensure proper operation:
* Standard bus pins A0..A15, D0..D7, GND, 5V, MREQ, IORQ, RD, WR, M1, RESET, INT and TX1/RX1 for some serial modes
* BUSRQ, BUSACK for all memory-mapped operations and programming
* WAIT for all IO and memory operations where the BusRaider inspects activity
* PAGE for operations involving instruction injection (includes single-step debugging)
# Processor boards
• [Original Z80 2.1 CPU board for RC2014](https://www.tindie.com/products/semachthemonkey/z80-cpu-v21-for-enhanced-bus-rc2014/)  **RECOMMENDED**

• [Steve Cousins Z180 processor board](https://www.tindie.com/products/tindiescx/sc111-z180-cpu-modulekit-for-rc2014/). To use this board to its full potential it [needs to be modified as shown in this blog post](  https://robdobson.com/2019/10/z180-50mhz-with-the-busraider/) (there’s a link to a video in there
too)  
# Memory boards
• [1MB Linear/Paged RAM/ROM](https://www.tindie.com/products/robdobson/1mb-linearpaged-ramrom-kit-for-rc2014/) **RECOMMENDED**. This board can be used to run Wayne Warthen’s RomWBW with RAM or ROM in the lower 512K. It is also fine to use to run as a linear board as the electronics allows switching into and out of page mode when the board mode jumper is in the LINEAR position. If using this board (or any that supports the PAGE line) then make sure you install the PAGE jumper on the BusRaider. Design files here: https://easyeda.com/robdobsn/1m-linear-paged-ram-rom-v3-0

• [64K RAM module for RC2014](https://www.tindie.com/products/semachthemonkey/64k-ram-module-forrc2014-z80-homebrew-computer) Note that this board does not support paging, so it does not work for single-step debugging or tracing.  
• [512K RAM/ROM ](https://www.tindie.com/products/semachthemonkey/512k-rom-512k-ram-romwbwmodule-for-rc2014/) This board does not support paging, so it does not work for single-step debugging or tracing.  
# USB Keyboard (connect to Pi Zero USB - not PWR)
A USB keyboard is used to interact with the target computer, set the WiFi settings, run tests, etc.  
Note that not all USB keyboard work.   
One that I have tested is the [Logitech K400](https://www.amazon.co.uk/Logitech-Wireless-Keyboard-Windows-Android/dp/B00XJ3LVPI) which is a wireless keyboard with a “unifying receiver”
[An OTG adapter](https://www.amazon.co.uk/Micro-Adapter-Male-Female-Black-x-2) is generally required for the micro USB connector on the Pi Zero (W)  
# HDMI Monitor and Cable
An HDMI monitor is used to see the main output from the BusRaider and memory-mapped graphics.  
Not all monitors work – the Pi is set in 1600x900 mode so the chosen monitor must be able to display this resolution and this is not supported by all monitors although the majority that I have tried do work and all modern monitors seem to work  
The HDMI connector on a Pi Zero is smaller than the standard HDMI so an [adapter is needed such as this one](https://thepihut.com/products/adafruit-mini-hdmi-plug-to-standard-hdmi-jack-adapter)
# Clock Module
It is **NOT** recommended to install a clock module or use any clock for the Z80 other than the one the BusRaider generates. If you decide to use an external clock module (or your processor board has a clock at a speed you are happy with) then you **MUST** remove the CLOCK jumper on the BusRaider or you will have a clash of clocks.  
It is strongly recommended to use the clock the BusRaider generates as this can be varied to approximate the speed of an original computer such as ZX Spectrum or TRS80. If you wish to use the BusRaider clock generation then the CLOCK jumper must be fitted on the BusRaider.
# Serial Port Board
A serial port (68B50 / Z80 SIO / etc) can be used but this is **NOT** necessary assuming the software you wish to run on the Z80 supports the standard RC2014 68B50 as the the BusRaider can emulate a 6850 without the need for a separate board.  
# Visual Studio Code Z80 Add-On
To do single-step debugging of Z80 code an add-on to Visual Studio Code called [Z80 Debug](https://github.com/maziac/z80-debug) is used. This performs single-step debugging of Z80 programs and shows register and memory contents in a modern UI.
