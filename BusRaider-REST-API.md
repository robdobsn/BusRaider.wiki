| Partial URL | Verb | Description | e.g. request | e.g. response |
| ----------- | ---- | -------------------------- | -------- | --------- |
| v | GET | Get the system name and version of RIC | v | {"sysType":"BusRaiderESP32", "version":"2.0.040"} |
| w/<ssid>/<password> OR w/<ssid>/<password>/<hostname> | GET | Specify WiFi credentials. On networks supporting mDNS defining the hostname can allow some browsers (for instance Chrome) to access by name. | w/ssid/pw/br|{"rslt":"ok"} |
| wc | GET | Clear WiFi credentials | wc | {"rslt":"ok"} |
| reset | GET | Schedule a reset of the ESP32 in around 1 second | reset | {"rslt":"ok"} |
| ntp | GET | Setup Network Time Service. Example gmo is GMT offset, dst is Daylight Savings Time (0/1), s1, s2 and s3 are names of ntp servers | ntp/gmo/dst/s1/s2/s3 | {"rslt":"ok"} |
| reformatfs | GET | Reformat file system can be SPIFFS or SD | reformatfs/spiffs | {"rslt":"ok"} |



