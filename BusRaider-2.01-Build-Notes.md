## Useful resources
[Bill of Materials](https://github.com/robdobsn/PiBusRaider/blob/master/PCB/V2-01/BusRaider%20V2.01%20BOM.csv)  
## Sources for Raspberry Pi Zero
[UK Pimoroni Pi Zero W (with pre-soldered headers)](https://shop.pimoroni.com/products/raspberry-pi-zero-wh-with-pre-soldered-header)
[US Adafruit Pi Zero W (with pre-soldered headers)](https://www.adafruit.com/product/3708)
## Amended Component Values
Note that some component values are amended from those described on the PCB
* U10 is specified 74HCT74 on the PCB but should be 74HC74
* R4 may be supplied as 220 ohm, 470 ohm or 1K resistor (all function fine)
* C4 may be supplied as 10uF or 100uF (either functions fine)
* R2 may be supplied as 22K or 47K resistor array (either functions fine)
## Construction comments
* In the build video I install the capacitors C1 and C4 before soldering the 2x40 pin bus connector. I would recommend soldering the connector first as the board becomes wobbly when you do it the way I did in the video
* I generally find it easier to add components in height order with the least-high components being added first. This enables you to make use of gravity to hold components in place and avoids having to solder over a high component when trying to reach a lower one
* I supply a single M2.5 x 18mm screw with an 11mm spacer for securing the Raspberry Pi zero
