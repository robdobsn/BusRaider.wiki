Machine options can be set through the Web UI. Next to the drop-down list for machines in the Web UI is a settings button (gear wheel). Pressing this button enters an editor in which JSON can be entered. If you are not familiar with JSON (Javascript Object Notation) then this Wikipedia article is a good place to start https://en.wikipedia.org/wiki/JSON

When a machine is selected (via the drop-down list) these settings will automatically be applied. 

Top-level options available are as follows:

| json-name     | json-value/example    | default  | description  |
| ------------- |:-------------:| -----:|-----:|
| name | name-of-machine | name-of-machine | should always match the name of the machine in the drop-down list |
| emulate6850   | 0 or 1        | 1     |  turn on (1) or off (0) 68B50 emulation - see notes below for more details |
| clockHz     | 1000000 | default-machine-speed | sets the Z80 clock speed (can be changed in the UI) |
| load  | a-file-name | "" | allows a file to be specified which will be loaded when the machine starts/changes |
| keyboardType | "US", "UK", "FR", "DE", "IT", "ES"  | "UK" | Sets the keyboard mapping used for Serial Terminal machines - other machines use different keyboard mappings |
| hw | json-list-of-hardware  | [] | allows specific hardware to be configured, e.g. the 1MB Linear/Paged RAM/ROM card which is described below |



#Examples
An example for a Serial Terminal:
[Disabling 68B50 Emulation](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/BusRaiderDisable68B50Emulation.JPG)

A second example is for a Z80 target machine:
[A TRS80 at Double-speed and auto-loading Level 1 ROM](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/BusRaiderDoubleSpeedTRS80Level1Rom.JPG)

Finally an example of the default settings for 1MB Linear/Paged RAM/ROM board:
[Default options for 1MB Linear/Paged RAM/ROM](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/BusRaiderOptsRAMROM.JPG)

Further Notes:

- "emulate6850" is particularly useful for Serial Terminal machines. It and allows 68B50 emulation to be turned off - for instance if these ports are being used by other hardware including a real 68B50. When emulate6850 is turned on (the default) the BusRaider monitors the IO accesses of the Z80 to IO where the RC2014’s 68B50 hardware is found and performs the functions of the UART – thus removing the need to actually have the UART in place. The line: "emulate6850": 0 in the JSON file disables this emulation. 
- From an implementation perspective you may want to know that these settings are stored in hidden files (one per machine) on the file system of the ESP32.

