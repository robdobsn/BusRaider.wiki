# The BusRaider
The BusRaider provides a wealth of features for an RC2014-based retro-computer:
* WiFi with a web-based UI to allow programs to be quickly run and managed
* Memory-mapped video and keyboard functionality (which can emulate many 1970’s/80’s era computers
* such as the Sinclair ZX Spectrum and Tandy TRS-80)
* Single-step debugging of Z80 programs (including breakpoints, register and memory inspection)
* Serial terminal on Pi display with a mirror onto the Web UI with emulation of ANSI and H19 terminal
* escape codes including 8/16/256 colour support
* Tracing of every bus access the Z80 makes with streaming over WiFi
* Telnet support for local or remote access to a serial-enabled machine (or 6850 emulator)
* Demo-mode to allow you to show off your RC2014’s amazing abilities at the click of a button!
* Bus control functionality allowing a REST API to be used to set addr, data, MREQ strobe, WR, etc
It’s also a new way to run retro software, including games, neither a clone of a retro computer or a pure emulator
but a blend of the two. It uses a real retro computer (the RC2014) as its base, so the code runs on a genuine Z80 but
the aspects which are unique to the specific retro computer (such as memory-mapped display, keyboard, etc) are
emulated by code running in bare-metal mode on a Raspberry Pi Zero. In addition, the BusRaider enables programs
to be uploaded rapidly over WiFi (for instance in the snapshot formats commonly used to store entire system state
in games machines, plus single step debugging of Z80 programs
# Building and Testing BusRaider
[Building and Testing BusRaider](https://github.com/robdobsn/PiBusRaider/wiki/Building-and-Testing-BusRaider)
# Ensuring BusRaider Firmware is Up-To-Date
[Updating the Pi and ESP32 Firmware](https://github.com/robdobsn/PiBusRaider/wiki/Updating-the-Pi-and-ESP32-Firmware)  