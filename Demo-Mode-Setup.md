The BusRaider supports a demonstration (Demo) mode as follows:
* A file called demo.json must be present on the ESP32 file system (I expect this will be true for the SD Card system instead once implemented and assuming an SD Card is installed in the BusRaider)
* The demo.json file must have contents following the description and example below
* When the DEMO button is pressed (this is below the ESP32 RESET button to the right of the ESP32 when looking at the component side), the BusRaider will rotate through each of the options described in the demo file (one per click of the button).

The format of the demo.json file is JSON (Javascript Object Notation) https://en.wikipedia.org/wiki/JSON 

The file must contain a list called “demo” which is a list of objects, each one describing one demonstration case. The demonstration case object can have the following name/value pairs:
* "file": the name of the file (which must be on the ESP32 file system) to execute in this demonstration case
* “mc”: the name of the machine to be run the demonstration case on
* “preload”: a list of files which need to also be loaded into the target machine in order for the demonstration case to run properly

For example here is a Demo Mode file which runs a number of programs on different machines. Each time the Demo button is pressed a different game or system ROM prompt will be started on the specified machine.

`{"demo":

  [

    {"file":"level1.rom", "mc":"TRS80"},

    {"file":"galinv1d.cmd", "mc":"TRS80", "preload":["level1.rom"]}

    {"file":"48.rom", "mc":"ZX Spectrum"},

    {"file":"lissajous.rom", "mc":"Rob's Z80"}

  ]

}`
