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
`T: WebServer: Adding API w type Callback`
`T: WebServer: Adding API wc type Callback`
`T: WebServer: Adding API wax type Callback`
`T: WebServer: Adding API wai type Callback`
`T: WebServer: Adding API mq type Callback`
`T: WebServer: Adding API reset type Callback`
`T: WebServer: Adding API checkupdate type Callback`
`T: WebServer: Adding API v type Callback`
`T: WebServer: Adding API loglevel type Callback`
`T: WebServer: Adding API logmqtt type Callback`
`T: WebServer: Adding API loghttp type Callback`
`T: WebServer: Adding API logpt type Callback`
`T: WebServer: Adding API logserial type Callback`
`T: WebServer: Adding API logcmd type Callback`
`T: WebServer: Adding API ntp type Callback`
`T: WebServer: Adding API ntpget type Callback`
`T: WebServer: Adding API reformatfs type Callback`
`T: WebServer: Adding API filelist type Callback`
`T: WebServer: Adding API fileread type Callback`
`T: WebServer: Adding API deleteFile type Callback`
`T: WebServer: Adding API uploadtofileman type Callback`
`T: WebServer: Adding API espFirmwareUpdate type Callback`
`T: WebServer: Adding API cmdScheduleGet type Callback`
`T: WebServer: Adding API cmdScheduleSet type Callback`
`T: WebServer: Adding API targetcmd type Callback`
`T: WebServer: Adding API targetcmd type Callback`
`T: WebServer: Adding API sendfiletotargetbuffer type Callback`
`T: WebServer: Adding API appendfiletotargetbuffer type Callback`
`T: WebServer: Adding API runfileontarget type Callback`
`T: WebServer: Adding API uploadpisw type Callback`
`T: WebServer: Adding API uploadappend type Callback`
`T: WebServer: Adding API uploadtofileman type Callback`
`T: WebServer: Adding API uploadandrun type Callback`
`T: WebServer: Adding API querystatus type Callback`
`T: WebServer: Adding API querycurmc type Callback`
`T: WebServer: Adding API setmcjson type Callback`
`T: WebServer: Adding API queryESPHealth type Callback`
`T: WebServer: Adding API espFirmwareUpdate type Callback`
`T: WebServer: Adding API sendKey type Callback`
`T: WebServer: serveStaticFiles url /files/spiffs folder /spiffs/`
`T: WebServer: serveStaticFiles url /files/sd folder /sd/`
`N: CommandSerial: config {"portNum":1,"baudRate":2000000,"rxBufSize":32768}`
`N: CommandSerial: portNum 1, baudRate 2000000, rxPin 16, txPin 17`
`NetLog: Setup from {}`
`NetLog: logLevel 0, mqttFlag 0 topic , httpFlag 0, ip , port 5076, url , serialF                                                                       lag 1, serialPort 0, cmdSerial 0, papertrailFlag 0, host , port 5076`
`T: MachineInterface: config {"portNum":2,"baudRate":115200,"wsPath":"/ws","demoP                                                                       in":0}`
`T: MachineInterface: HW version detect wrote 1 got 0 wrote 0 got 1 so hwVersion                                                                        = 20`
`T: MachineInterface: portNum 2, baudRate 115200`
`T: MachineInterface: portNum 2, baudRate 115200, rxPin 26, txPin 25`
`N: WiFiManager: notConn WiFi.begin SSID rdint01`

`T: WiFiManager: Event SYSTEM_EVENT_STA_CONNECTED`
`T: WiFiManager: Event SYSTEM_EVENT_STA_GOT_IP`
`N: WiFiManager: GotIP 192.168.86.123`
`N: WiFiManager: mDNS responder started with hostname busraider201`
`N: WebServer: begun`