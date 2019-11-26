## Recommended Programming Methods
* [Programming the Pi SD Card](https://github.com/robdobsn/PiBusRaider/wiki/Programming-the-Pi-SD-Card) (recommended)
* [Programming the ESP32 using the Over-the-Air (OTA) method](https://github.com/robdobsn/PiBusRaider/wiki/Programming-the-ESP32-using-the-Over-the-Air-(OTA)-method) (recommended BUT only works if the ESP32 is already running BusRaider software and has the same Flash partition layout)

## Other techniques for programming the Pi and ESP32 include:
* Programming the ESP32 using PlatformIO in Visual Studio Code (recommended if the ESP32 has not been programmed previously or has a different Flash partition layout)
* Programming the ESP32 using Python, esptool.py and binary files (not recommended)
* Programming the Pi using the Over-the-Air (OTA) method (only temporarily programs the Pi - the new firmware is NOT written to the Pi SD card and the Pi will revert to the previous version after restart - so it is really only useful for testing while developing new Pi software)
* Programming the Pi using PlatformIO in Visual Studio Code (has the same limitation as the OTA method above)
