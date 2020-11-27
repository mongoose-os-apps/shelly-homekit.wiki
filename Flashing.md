## Updating from stock firmware

  * Watch a 2 minute [video](https://www.youtube.com/watch?v=BZc-kp4dDRw).

    * Shelly 1: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-Shelly1.zip`
    * Shelly 1L: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-Shelly1L.zip`
    * Shelly 1PM: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-Shelly1PM.zip`
    * Shelly 2: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-Shelly2.zip`
    * Shelly 2.5: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-Shelly25.zip`
    * Shelly I3: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-ShellyI3.zip`
    * Shelly Plug: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-ShellyPlug.zip`
    * Shelly Plug S: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-ShellyPlugS.zip`
    * Shelly U: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-ShellyU.zip`

   * Download one of the release builds (see [Releases](https://github.com/mongoose-os-apps/shelly-homekit/releases)) or build a firmware package yourself (see [Development](https://github.com/mongoose-os-apps/shelly-homekit/wiki/Development)).

 * Upload to a plain HTTP (not HTTPS) server. Use local server, e.g. Mongoose binary.

 * Send HTTP request to current device IP with the address of the firmware, 
   * e.g. navigate your browser to `http://192.168.11.75/ota?url=http://192.168.11.30:8080/build/fw.zip`
   * `192.168.11.75` is the Shelly device IP, `192.168.11.30:8080` is an HTTP server on local machine.

  * For the impatient, I have latest build of the firmware uploaded to my server:
    * For Shelly1: `http://rojer.me/files/shelly/shelly-homekit-Shelly1.zip`
    * For Shelly25: `http://rojer.me/files/shelly/shelly-homekit-Shelly25.zip`

 * If everything goes well, after 30 seconds or so you will see led blinking (see LED indication section [here](LED-indication))
   and a different web interface at the same device address.

  * Script for an automated way to update your devices (see below).
    * ./flash_shelly.py hostname  (for single device)
    * ./flash_shelly.py -a  (for all devices on the network)

***

## Reverting to stock firmware

 It is possible to revert back to stock firmware.

 * You can revert to stock firmware via the device webUI by clicking the "Revert" button, see [here](System-Settings) 
 * Stock firmware for can be downloaded from the official URL's below, and upload via web interface.:
   * [Shelly 1](https://api.shelly.cloud/firmware/SHSW-1.zip)
   * [Shelly 1L](https://api.shelly.cloud/firmware/SHSW-L.zip)
   * [Shelly 1PM](https://api.shelly.cloud/firmware/SHSW-PM.zip)
   * [Shelly 2](https://api.shelly.cloud/firmware/SHSW-21.zip)
   * [Shelly 2.5](https://api.shelly.cloud/firmware/SHSW-25.zip)
   * [Shelly I3](https://api.shelly.cloud/firmware/SHIX3-1.zip)
   * [Shelly Plug](https://api.shelly.cloud/firmware/SHPLG.zip)
   * [Shelly Plug S](https://api.shelly.cloud/firmware/SHPLG-S.zip)
   * [Shelly Plug U](https://api.shelly.cloud/firmware/SHPLG-U.zip)

 * Script for an automated way to revert your devices to stock firmware (see below).
    * ./flash_shelly.py -m revert hostname


***

## Script

There is a Python script works with macOS / Linux (it should also work with windows, but it has yet to be tested). It can be downloaded [here](../archive/master.zip), simply download the zip, unpack and in terminal navigate to the tools folder and run the command. 
  * i.e `./flash_script.py -a` will scan your network for all available devices and ask you if you wish to flash the found device(s) to homekit firmware. 

Requirements: Python 3.6 or later.

You can do various things with the script see bellow:
```
usage: flash_shelly.py [-h] [-m {homekit,keep,revert}] [-a] [-l] [-e [EXCLUDE [EXCLUDE ...]]] [-n] [-y] [-V VERSION]
                       [--variant VARIANT] [-v {0,1}]
                       [hosts [hosts ...]]

Shelly HomeKit flashing script utility

positional arguments:
  hosts

optional arguments:
  -h, --help            show this help message and exit
  -m {homekit,keep,revert}, --mode {homekit,keep,revert}
                        Script mode.
  -a, --all             Run against all the devices on the network.
  -l, --list            List info of shelly device.
  -e [EXCLUDE [EXCLUDE ...]], --exclude [EXCLUDE [EXCLUDE ...]]
                        Exclude hosts from found devices.
  -n, --assume-no       Do a dummy run through.
  -y, --assume-yes      Do not ask any confirmation to perform the flash.
  -V VERSION, --version VERSION
                        Force a particular version.
  --variant VARIANT     Prerelease variant name.
  -v {0,1}, --verbose {0,1}
                        Enable verbose logging level.
```

macOS / Linux example:
  * `./flash_shelly.py -la` this will list all available shelly devices and report the current firmware version that is available.
  * `./flash_shelly.py -am keep` this will update all available shelly devices on the current firmware type (Stock or HomeKit) to latest version.
  * `./flash_shelly.py hostname` this will update the device hostname to current firmware version that is available.
  * `./flash_shelly.py -m revert hostname` this will revert the device hostname to latest stock firmware version that is available (this can also be used with -a `./flash_shelly.py -am revert` to revert all devices on the network).


Windows example:
  * `python3 flash_shelly.py -la` this will list all available shelly devices and report the current firmware version that is available.
  * `python3 flash_shelly.py -am keep` this will update all available shelly devices on the current firmware type (Stock or HomeKit) to latest version.
  * `python3 flash_shelly.py hostname` this will update the device hostname to current firmware version that is available.
  * `python3 flash_shelly.py -m revert hostname` this will revert the device hostname to latest stock firmware version that is available (this can also be used with -a `python3 flash_shelly.py -am revert` to revert all devices on the network).

## Script Fails to run

If the script fails to run becasue of 'Failed to lookup version information' try running following commands in a Terminal session to fix the issue.

  * `python3 -c 'import ssl; print(ssl.get_default_verify_paths())'`
  * `ls -l /etc/ssl/`
