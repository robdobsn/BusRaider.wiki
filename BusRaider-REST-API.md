| Partial URL | Verb | Description | e.g. request | e.g. response |
| ----------- | ---- | -------------------------- | -------- | --------- |
| v | GET | Get the system name and version of RIC | v | {"sysType": "BusRaiderESP32", "version": "2.0.040"} |
| w | GET | Specify WiFi credentials. On networks supporting mDNS defining the hostname (optional parameter) can allow some browsers (for instance Chrome) to access by name. | w/ssid/pw/hostname |{"rslt":"ok"} |
| wc | GET | Clear WiFi credentials | wc | {"rslt":"ok"} |
| reset | GET | Schedule a reset of the ESP32 in around 1 second | reset | {"rslt":"ok"} |
| ntp | GET | Setup Network Time Service. Example gmo is GMT offset, dst is Daylight Savings Time (0/1), s1, s2 and s3 are names of ntp servers | ntp/gmo/dst/s1/s2/s3 | {"rslt":"ok"} |
| reformatfs | GET | Reformat file system can be SPIFFS or SD | reformatfs/spiffs | {"rslt":"ok"} |
| filelist | GET | List the files and get file system info on a file system. Parameter can be blank (use default), SPIFFS or SD | filelist/spiffs |{"req": "filelist", "rslt": "ok", "fsName": "spiffs", "fsBase": "/spiffs", "diskSize": 1013036.00, "diskUsed": 0.00, "folder": "/spiffs/", "files": []} |
| fileread | GET | Read a text file from file system (text only) | fileread/home.css | … the text content of the file … |
| filedelete | GET | Delete a file from file system | filedelete/test.txt | {"req":"filedelete/test.txt","rslt":"ok"} OR {"req":"filedelete/test.txt","rslt":"fail"} |
| uploadtofileman | POST | Upload a file to the file system | Note: this API endpoint is only directly usable from HTTP. Uses the regular HTTP file upload protocol |
| espFirmwareUpdate | POST | Firmware update the ESP32 | Note: see example scripts in the GitHub repo | |
| targetcmd | GET | Run a command on the Pi related to the target hardware | targetcmd/cleartarget OR targetcmd/programtarget OR targetcmd/programandreset OR targetcmd/flashtarget OR targetcmd/resettarget | {"rslt":"ok"} |
| sendfiletotargetbuffer | GET | Send a file from the file system to the target buffer. Parameters using REST syntax (xxxx 
= 16bit hex number): baseAaddr=xxxx | sendfiletotargetbuffer | {"rslt":"ok"} |
| appendfiletotargetbuffer| GET | Append a file from the file system to the target buffer. Parameters using REST syntax (xxxx = 16bit hex number): baseAaddr=xxxx | appendfiletotargetbuffer | {"rslt":"ok"} |
| runfileontarget | GET | Run a file from the file system directly on the target | runfileontarget | {"rslt":"ok"} |
| uploadpisw | POST | Upload software for the Pi | Uses HTTP file transfer protocol | | 
| uploadappend | POST | Upload file and append to target buffer | Uses HTTP file transfer protocol | | 
| uploadandrun | POST | Upload file and run directly on target | Uses HTTP file transfer protocol | | 
| querystatus| GET | Query status of system | querystatus | {"cmdName": "getStatusResp", "machineList": ["Serial Terminal ANSI", "Serial Terminal H19", "TRS80" ,"Rob's Z80", "ZX Spectrum"], "machineCur":"Serial Terminal ANSI", "clockHz": "7373000", "msgIdx": 0, "dataLen": 0} | 
| querycurmc | GET | Query current machine | querycurmc | {"name":"Serial Terminal ANSI","hw":[{"name": "RAMROM", "enable": 1, "pageOut": "busPAGE", "bankHw": "LINEAR", "memSizeK": 1024, "memOpt": "STAYBANKED", "flashProtect": 1}]} |
| setmcjson | POST | Set machine options. JSON POST data format is the same as returned by querycurmc | setmcjson | {"rslt":"ok"} |
| queryesphealth | GET | Get health information from ESP32 | queryesphealth | "espHealth":{"wifiIP": "192.168.86.57", "wifiConn": "C", "ssid": "rdint01", "MAC": "80:7d:3a:f8:6:54", "RSSI": -60, "espV": "2.0.040", "espHWV": "22"} | 
| sendkey | GET | Send a keyboard key to target. Values are integers that would be received from a USB keyboard. | sendkey/kc/usbc/modc | |

