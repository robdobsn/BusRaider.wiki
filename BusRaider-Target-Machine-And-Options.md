The target machines currently supported (which are selected using the Web UI) are as follows:  

* TRS80 – seems to work pretty well with level1 ROM functionality and games such as Galaxy Invasion have been played extensively – purely for testing purposes of course :)  
* ZX Spectrum – a partial implementation of emulation for the ZX Spectrum. It provides display graphics (currently excluding border colour handling), keyboard and interrupt emulation (without accurate timing). Some Spectrum games have been tested and seem to work ok – others not so much. File format support for SNA, Z80 and ZTX formats have been attempted with mixed success.  
* Serial Terminal ANSI and Serial Terminal H19 – these machines emulates a serial terminal (ANSI and H19 escape support) on the HDMI output of the Pi (with mirroring to the WebUI). In addition Telnet is supported over WiFi to allow a session to be run from a remote machine. Also, a UART is not necessary on the target machine as the 6850 is (optionally) emulated.  

You will probably have a favourite machine that you would like to use at this stage so select this from the drop-down list.

# Machine Options

In addition, some machine options can be set through the Web UI. Next to the drop-down list for machines in the Web UI is a settings button (gear wheel). Pressing this button enters an editor in which JSON can be entered. If you are not familiar with JSON there are some resources listed in Demo Mode section.

Firstly, here’s an example for a Serial Terminal:

The "name" should always match the name of the machine in the drop-down list – hopefully the code I’ve inserted should ensure this is always the case but it is best not to change it as things could become confused. Options include:

* "emulate6850" is particularly useful for Serial Terminal machines. By default 68B50 emulation is turned on for Serial Terminal machines. This option allows that emulation to be turned off - for instance if these ports are being used by other hardware including a real 68B50. When emulate6850 is turned on (the default) the BusRaider monitors the IO accesses of the Z80 to IO where the RC2014’s 68B50 hardware is found and performs the functions of the UART – thus removing the need to actually have the UART in place. The line: "emulate6850": 0 in the JSON file disables this emulation.

* The "hw" section is used to support configuration of physical hardware such as how paged RAM boards could be
handled. The following example 

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

A second example is for a Z80 target machine:

* "clockHz" can be set on any machine (including Serial Terminal) and controls the initial clock speed generated
* "load" allows a file to be specified which will be loaded on startup.

Other options include:

* keyboardType - can be set to one of "US", "UK", "FR", "DE", "IT", "ES"

When a machine is selected these settings will automatically be applied.

From an implementation perspective you may want to know that these settings are stored in hidden files (one per machine) on the file system of the ESP32.
