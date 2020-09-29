There is a script that works with macOS / Linux that can be downloaded [here](../archive/master.zip), simply download the zip, unpack and in terminal navigate to the tools folder and run the command. 
  * i.e `./flash_script.sh -a` will scan your network for all available devices and ask you if you wish to flash the found device(s) to homekit firmware.

You can do various things with the script see bellow:

```
Shelly HomeKit flashing script utility
Usage: ./flash_shelly.sh -{m|l|a|e|n|y|V|h} {hostname(s) optional}
 -m {homekit|revert|keep}   Script mode.
 -l                         List info of shelly device.
 -a                         Run against all the devices on the network.
 -e                         Exclude hosts from found devices.
 -n                         Do a dummy run through.
 -y                         Do not ask any confirmation to perform the flash.
 -V {version number}        Force a particular version.
 -h                         This help text.
```

for example:
  * `./flash_shelly.sh -la` this will list all available shelly devices and report the current firmware version that is available.
  * `./flash_shelly.sh -am keep` this will update all available shelly devices and update current firmware type (Stock or HomeKit) to latest version.
  * `./flash_shelly.sh hostname` this will update the device hostname to current firmware version that is available.
