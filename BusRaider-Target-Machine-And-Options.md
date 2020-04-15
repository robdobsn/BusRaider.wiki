The target machines currently supported (which are selected using the Web UI) are as follows:  

* TRS80 – seems to work pretty well with level1 ROM functionality and games such as Galaxy Invasion have been played extensively – purely for testing purposes of course :)  
* ZX Spectrum – a partial implementation of emulation for the ZX Spectrum. It provides display graphics (currently excluding border colour handling), keyboard and interrupt emulation (without accurate timing). Some Spectrum games have been tested and seem to work ok – others not so much. File format support for SNA, Z80 and ZTX formats have been attempted with mixed success.  
* Serial Terminal ANSI and Serial Terminal H19 – these machines emulates a serial terminal (ANSI and H19 escape support) on the HDMI output of the Pi (with mirroring to the WebUI). In addition Telnet is supported over WiFi to allow a session to be run from a remote machine. Also, a UART is not necessary on the target machine as the 6850 is (optionally) emulated.  

You will probably have a favourite machine that you would like to use at this stage so select this from the drop-down list.

# Machine Options

In addition, some machine options can be set through the Web UI. Next to the drop-down list for machines in the Web UI is a settings button (gear wheel). Pressing this button enters an editor in which JSON can be entered. If you are not familiar with JSON there are some resources listed in Demo Mode section.

Firstly, here’s an example for a Serial Terminal:

The "name" should always match the name of the machine in the drop-down list – hopefully the code I’ve inserted should ensure this is always the case but it is best not to change it as things could become confused. Options include:

* "emulated6850" is specific to Serial Terminal machines. It enables software that monitors the IO accesses of the Z80 to IO where the RC2014’s 6850 hardware is found and performs the functions of the UART – thus removing the need to actually have the UART in place (if it is only used for driving the serial terminal).

* The "hw" section is used to support configuration of physical hardware such as how paged RAM boards could be
handled (see PAGED RAM BOARDS).

A second example is for a Z80 target machine:

* "clockHz" can be set on any machine (including Serial Terminal) and controls the initial clock speed generated
* "load" allows a file to be specified which will be loaded on startup.

When a machine is selected these settings will automatically be applied.

From an implementation perspective you may want to know that these settings are stored in hidden files (one per machine) on the file system of the ESP32.
