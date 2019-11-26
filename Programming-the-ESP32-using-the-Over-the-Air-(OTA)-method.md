If the ESP32 has been previously programmed with BusRaider software it is quite simple to update the firmware over-the-air using a WiFi connection.
> NOTE: This method will not work if the Flash partition layout of the ESP32 has changed. Sometimes the partition layout has to be changed (it was changed between releases 2.0.16 and 2.0.32 for instance due to ESP32 compiler updates).
> NOTE: The ESP32 must already be connected to a WiFi network for this method to work
> NOTE: This method uses the curl program which is distributed with Linux and is now part of Windows too
# Steps to program
`curl -F "data=@firmware.bin" http://busraiderip/espFirmwareUpdate`
