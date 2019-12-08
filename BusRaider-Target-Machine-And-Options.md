The target machines currently supported (which are selected using the Web UI) are as follows:  

* TRS80 – seems to work pretty well with level1 ROM functionality and games such as Galaxy Invasion have been played extensively – purely for testing purposes of course :)  
* ZX Spectrum – a partial implementation of emulation for the ZX Spectrum. It provides display graphics (currently excluding border colour handling), keyboard and interrupt emulation (without accurate timing). Some Spectrum games have been tested and seem to work ok – others not so much. File format support for SNA, Z80 and ZTX formats have been attempted with mixed success.  
* Serial Terminal ANSI and Serial Terminal H19 – these machines emulates a serial terminal (ANSI and H19 escape support) on the HDMI output of the Pi (with mirroring to the WebUI). In addition Telnet is supported over WiFi to allow a session to be run from a remote machine. Also, a UART is not necessary on the target machine as the 6850 is (optionally) emulated.  

You will probably have a favourite machine that you would like to use at this stage so select this from the drop-down list.

# Machine Options

In addition, some machine options can be set through the Web UI.