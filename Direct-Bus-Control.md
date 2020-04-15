Control of the bus is available via a specific section of the REST API (over WiFi). This allows direct control over bus actions such as setting the address bus, setting/getting the data bus, setting processor control lines High/Low at will. This functionality is particularly useful for setting up tests of hardware under development. The API can be accessed via the regular WiFi connection and can even be used directly from a browser address bar.

For example:

```
http://busraideripaddr/targetcmd/rawBusControlOn
```

Where: busraiderapiaddr is the IP Address of your BusRaider.

The response should be something like:
```
{"cmdName":"rawBusControlOnResp","err":"ok","raw":"3fe6d033","pib":"fe","ctrl":"MIRW.","msgIdx":0,"dataLen":0}
```

The important part here is the “err”:”ok” which indicates the command completed successfully. The additional
information isn’t relevant right now but is explained later on.

The commands available are as follows:
* rawBusControlOn / rawBusControlOff
* rawBusWaitDisable / rawBusWaitClear
* rawBusTake / rawBusRelease
* rawBusClockEnable / rawBusClockDisable
* rawBusSetAddress / rawBusSetData
* rawBusSetLine
* rawBusGetData

As an example, here is a Python script to exercise the bus:

```
# Import the requests library
import requests
url = "http://busraideripaddr/targetcmd/"
# Disable BusRaider's managed control of the bus
req = requests.request("get", url + "rawBusControlOn")
print(req.json())
# Disable and clear WAIT state generation
req = requests.request("get", url + "rawBusWaitDisable")
req = requests.request("get", url + "rawBusWaitClear")
# Take control of the bus
req = requests.request("get", url + "rawBusTake")
# Set the address bus to 1234 hexadecimal
req = requests.request("get", url + "rawBusSetAddress/1234")
# Set the data bus to 55 hexadecimal
req = requests.request("get", url + "rawBusSetData/55")
# Write to memory at this address
req = requests.request("get", url + "rawBusSetLine/MREQ/0")
req = requests.request("get", url + "rawBusSetLine/WR/0")
req = requests.request("get", url + "rawBusSetLine/WR/1")
req = requests.request("get", url + "rawBusSetLine/MREQ/1")
# Note that BUSRQ isn't released or control returned to BusRaider
# This is to ensure the test condition can be viewed as required
# To restore control either use rawBusRelease and rawBusControlOff
# Or just reset the system
```
