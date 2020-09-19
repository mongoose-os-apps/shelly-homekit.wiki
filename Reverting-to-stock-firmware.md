It is possible to revert back to stock firmware.

Stock firmware for can be downloaded from the official site:
 * [Shelly 1](http://api.shelly.cloud/firmware/SHSW-1.zip)
 * [Shelly 1PM](http://api.shelly.cloud/firmware/SHSW-PM.zip)
 * [Shelly 2](http://api.shelly.cloud/firmware/SHSW-21.zip)
 * [Shelly 2.5](http://api.shelly.cloud/firmware/SHSW-25.zip)
 * [Shelly Plug S](http://api.shelly.cloud/firmware/SHPLG-S.zip)

Download it and upload via web interface (this firmware does not support pulling from a remote URL).

Script [here](../blob/master/tools/flash_shelly.sh) for an automated way to revert your devices to stock firmware.
  * ./flash_shelly.sh -m revert hostname
