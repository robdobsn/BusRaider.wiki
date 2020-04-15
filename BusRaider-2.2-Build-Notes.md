## Useful resources
[Bill of Materials](https://github.com/robdobsn/PiBusRaider/blob/master/PCB/V2-2/BusRaider%20V2.2%20BOM.csv)  
## Sources for Raspberry Pi Zero
[UK Pimoroni Pi Zero W (with pre-soldered headers)](https://shop.pimoroni.com/products/raspberry-pi-zero-wh-with-pre-soldered-header)
[US Adafruit Pi Zero W (with pre-soldered headers)](https://www.adafruit.com/product/3708)

## Amended Component Values
Note that some component values are amended from those described on the PCB
* U10 should be 74HC74 and U13 should be 74HCT74
* R2 may be supplied as 22K or 47K resistor array (either functions fine)

## Construction comments
* I generally find it easier to add components in height order with the least-high components being added first. This enables you to make use of gravity to hold components in place and avoids having to solder over a high component when trying to reach a lower one
* I supply a single M2.5 x 18mm screw with an 11mm spacer for securing the Raspberry Pi zero
* An external SD card is not yet supported in software but the hardware has positions for either a [through-hole breakout-board from ProtoPic](https://www.proto-pic.co.uk/product/breakout-board-for-microsd-transflash/) or a surface-mount connector (see the Bill Of Materials for details). Neither is supplied with the kit.
