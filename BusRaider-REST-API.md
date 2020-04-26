| Partial URL | Verb | Description | e.g. request | e.g. response |
| ----------- | ---- | ----------- | ------------ | ------------- |
| v | GET | Get the system name and version of RIC | v | {"sysType":"BusRaiderESP32", "version":"2.0.040"} |
| v | GET | Get the system name and version of RIC | v | {"sysType":"BusRaiderESP32", "version":"2.0.040"} |
| w/<ssid>/<password> 

OR

w/<ssid>/<password>/<hostname> |

GET |

Specify WiFi credentials.

On networks supporting mDNS defining the hostname can allow some browsers (for instance Chrome) to access by name

|

w/myssid/mypassword/busraider

{"rslt":"ok"}

|

| wc | GET | Clear WiFi credentials | wc | {"rslt":"ok"} |
| reset | GET | Schedule a reset of the ESP32 in around 1 second | reset | {"rslt":"ok"} |
