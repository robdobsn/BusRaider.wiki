In version 2+ of BusRaider the ESP32 is a stand-alone module.  
![ESP32 D1 Mini Module](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/ESP32%20D1%20Mini%20Module.JPG)  
This can be tested by attaching a micro-USB cable and using a terminal emulator such as:
* [TeraTerm (Windows)](https://ttssh2.osdn.jp/index.html.en)
* Screen (Linux/Mac) - part of most OSX and most linux distributions  
## Sample Terminal output
You will need to find the right serial port for the board and select 115200 baud, no parity, 8 data bits and 1 stop bit and you should see something like this:  
`rst:0x1 (POWERON_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)`  
`configsip: 0, SPIWP:0xee`  
`clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00`  
`mode:DIO, clock div:2`  
`load:0x3fff0018,len:4`  
`load:0x3fff001c,len:1044`  
`load:0x40078000,len:8896`  
`load:0x40080400,len:5828`  
`entry 0x400806ac`  
`N: BusRaiderESP32 2.0.035 (built Nov 25 2019 13:16:43)`  
`T: StatusIndicator: setup name wifiLed configStr {"hwPin":"13","onMs":200,"short                                                                       OffMs":200,"longOffMs":750}`  
`N: StatusIndicator: wifiLed pin 13(13) onLevel 1 onMs 200 shortMs 200 longMs 750`  
`N: FileManager: setup {"spiffsEnabled":1,"spiffsFormatIfCorrupt":1,"sdEnabled":1                                                                       ,"sdMOSI":"23","sdMISO":"19","sdCLK":"18","sdCS":"4"}`  
`N: FileManager: setup SPIFFS partition size total 1144811, used 756765`  
`W: FileManager: setup failed to init SD (error ESP_ERR_TIMEOUT)`  
`T: ConfigNVS: Config wifi ...`  
`T: ConfigNVS: Config wifi read: len(77) {"WiFiSSID":"rdint01","WiFiPW":"****","WiFiHostname":"busraider"} maxlen 100`  
`T: ConfigNVS: Config mqtt ...`  
`[E][Preferences.cpp:38] begin(): nvs_open failed: NOT_FOUND`
 `ConfigNVS: Config mqtt read: len(2) {} maxlen 200`
`T: ConfigNVS: Config netLog ...`  
`[E][Preferences.cpp:38] begin(): nvs_open failed: NOT_FOUND`  
`igNVS: Config netLog read: len(2) {} maxlen 200`  
`T: WiFiManager: Event SYSTEM_EVENT_WIFI_READY`  
`T: WiFiManager: Event SYSTEM_EVENT_STA_START`  
`T: ConfigNVS: Config mc ...`  
`T: ConfigNVS: Config mc read: len(169) {"name":"Serial Terminal ANSI","hw":[{"na                                                                       me":"RAMROM","enable":1,"pageOut":"busPAGE","bankHw":"LINEAR","memSizeK":1024,"m                                                                       emOpt":"STAYBANKED"}],"chips":1,"emulate6850":1} maxlen 500`  
`T: WebServer: Adding static resource /favicon.ico mime image/ico encoding  len 1                                                                       5405`  
`T: WebServer: Adding static resource /index.html mime text/html encoding  len 72                                                                       036`  
`T: WebServer: Adding static resource / mime text/html encoding  len 72036`
`T: WebServer: Adding static resource /TerminalEmulator.js mime text/javascript e                                                                       ncoding  len 5699`
`......`
# Problem Indications
If you don't see any output from the ESP32 then check the serial port and that the red LED on the ESP32 board is on. Make sure the baud rate and other serial settings are correct and try pressing the reset button. Each module sent out in the kit has been programmed and tested to this point so you shouldn't see an issue.  
If you don't see text which mentions BusRaiderESP32 but you do see some text then make sure the ESP32 has been programmed as explained in the section on [Updating the Pi and ESP32 Firmware](https://github.com/robdobsn/PiBusRaider/wiki/Updating-the-Pi-and-ESP32-Firmware)  
