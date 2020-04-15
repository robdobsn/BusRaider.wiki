Running a TRS80 involves simply selecting the machine from the drop-down menu. You will then see a screen like this:

![TRS80 Guff](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20TRS80%20Guff.jpg)

To get the machine working properly you will need to run a TRS80 ROM - I found one here: [TRS80 Level1 ROM](https://github.com/lkesteloot/trs80/tree/master/roms). This can be done by drag-and-drop to the run-immediately section or, ideally, download the level1.rom file to the file storage on the ESP32 and select the run option. You should see:

![Level1 ROM](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20TRS80%20Level%201%20Ready.jpg)

To find more software I've found the [TRS80 Software Archive](http://www.trs-80.com/wordpress/archive-search/) to be very helpful.

One game that I enjoy playing is Galaxy Invasion. The file I used for this is called galinv1d.cmd and can also be stored on the file storage. Running this you should see:

![Galaxy](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/V2.0.35%20TRS80%20Galaxy%20Invasion.jpg)

Note that for the TRS80 the F1 key is used for CLEAR. This is needed to start the Galaxy Invasion game. When running a program in this way the program is placed directly into memory using the BUSRQ/BUSACK mechanism and execution is performed by inserting a small "starter" program into the video buffer.

Part of this video concerns playing this [Playing Galaxy Invasion Fast](https://www.youtube.com/watch?v=TtGxvJQzTIk)

Have fun experimenting with this and other software.
