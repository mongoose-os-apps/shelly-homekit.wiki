## Updating from stock firmware

  * Watch a 2 minute [video](https://www.youtube.com/watch?v=BZc-kp4dDRw).

    * Shelly 1: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-Shelly1.zip`
    * Shelly 1PM: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-Shelly1PM.zip`
    * Shelly 2: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-Shelly2.zip`
    * Shelly 2.5: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-Shelly25.zip`
    * Shelly Plug S: `http://A.B.C.D/ota?url=http://rojer.me/files/shelly/shelly-homekit-ShellyPlugS.zip`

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

  * Script for an automated way to update your devices (see [here](../blob/master/tools/flash_shelly.sh)).
    * ./flash_shelly.sh hostname  (for single device)
    * ./flash_shelly.sh -a  (for all devices on the network)

## Reverting to stock firmware

 It is possible to revert back to stock firmware.

 * You can revert to stock firmware via the device webUI by clicking the "Revert" button, see [here](Firmware) 
 * Stock firmware for can be downloaded from the official URL's below, and upload via web interface.:
   * [Shelly 1](https://api.shelly.cloud/firmware/SHSW-1.zip)
   * [Shelly 1PM](https://api.shelly.cloud/firmware/SHSW-PM.zip)
   * [Shelly 2](https://api.shelly.cloud/firmware/SHSW-21.zip)
   * [Shelly 2.5](https://api.shelly.cloud/firmware/SHSW-25.zip)
   * [Shelly Plug S](https://api.shelly.cloud/firmware/SHPLG-S.zip)

 * Script for an automated way to revert your devices to stock firmware (see [here](../blob/master/tools/flash_shelly.sh)).
    * ./flash_shelly.sh -m revert hostname
