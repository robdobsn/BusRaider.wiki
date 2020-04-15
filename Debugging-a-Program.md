Before debugging a program you will need to install [Visual Studio Code](https://code.visualstudio.com/) and follow the instructions to set up the Z80 Debug add-on as explained on the [Z80 Debugger Plug In](https://github.com/maziac/z80-debug) page. Note that you do not need to install ZEsarUX as indicated in the notes as we will be using BusRaider in place of ZEsarUX. The next step is to follow [the author's instructions](https://github.com/maziac/z80- debug/blob/master/documentation/Usage.md) for creating a launch.json file in the .vscode folder of a new project.

Looking at the typical file in the Usage.md document you can see that there is a name/value pair called zhostname – highlighted in yellow below. This determines the device that the debugger will connect to and, in our case, it should be the BusRaider. In the example below I’ve chosen to connect to the IP address 192.168.86.192 which is my busraider’s IP address. You should see yours in the yellow text status box on the HDMI output from the Pi Zero.

```
"configurations": [
 {
 "type": "z80-debug",
 "request": "launch",
 "name": "Z80 Debugger",
 "zhostname": "192.168.86.192",
 "zport": 10000,
 "listFiles": [
 // "../rom48.list",
 {
 "path": "z80-sample-program.list",
 "useFiles": true,
"asm": "sjasmplus",
"mainFile": "main.asm"
 }
 ],
 "startAutomatically": false,
 "skipInterrupt": true,
 "commandsAfterLaunch": [
 //"-sprites",
 //"-patterns"
 ],
 "disassemblerArgs": {
 "esxdosRst": true
 },
 "rootFolder": "${workspaceFolder}",
 "topOfStack": "stack_top",
 "load": "z80-sample-program.sna",
 "smallValuesMaximum": 513,
 "tmpDir": ".tmp"
 }
```

The settings in this file are described in the Usage.md document and the most important are probably the listFiles and load settings. The contents of the load setting are currently sent to the BusRaider but, right now, they are ignored and the currently running program is debugged so it is necessary to ensure that this corresponds to the ones you setup the list file for.

The other values in the launch.json file should be set as described in the Usage.md document linked above. The support for debugging is still at an early stage and I haven’t worked out what a lot of it does myself. Some functionality will probably not work at all so we are all in new territory!

When you get Z80 Debug running – using the launch configuration above and selecting this by clicking the run option on the VS Code UI and the run button next to configuration Z80 Debug. You should see something like this:

![Debugging start](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/Debugging1.png)
And when you the press the pause button (in the toolbar towards the top-right – although yours might be
elsewhere as it is floating) you should see something like this:

![More debugging](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/Debugging2.png)

Due to the way the pause mechanism works it may take an additional step (down-arrow) to get the registers,
memory and disassembly in synch.