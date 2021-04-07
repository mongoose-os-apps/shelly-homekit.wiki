# Apple HomeKit firmware for Shelly devices

This firmware exposes Shelly devices as Apple HomeKit accessories.

Firmware is compatible with stock and can be uploaded via OTA (Watch a 2 minute [video](https://www.youtube.com/watch?v=BZc-kp4dDRw)), for more info take a look at the flashing wiki [here](https://github.com/mongoose-os-apps/shelly-homekit/wiki/Flashing#updating-from-stock-firmware).

Reverting to stock firmware is also possible [see here](https://github.com/mongoose-os-apps/shelly-homekit/wiki/Flashing#reverting-to-stock-firmware).

Summary of supported devices and features:
 * [Shelly 1](https://shelly.cloud/products/shelly-1-smart-home-automation-relay/), [Shelly 1PM](https://shelly.cloud/products/shelly-1pm-smart-home-automation-relay/)
   * Switch/lock/outlet/valve
   * Stateless input
   * Garage door opener mode
   * power measurement [Shelly 1PM](https://shelly.cloud/products/shelly-1pm-smart-home-automation-relay/)
 * [Shelly 1L](https://shelly.cloud/products/shelly-1l-single-wire-smart-home-automation-relay/)
   * Switch/lock/outlet/valve
   * Stateless input
 * [Shelly Plug](https://shelly.cloud/products/shelly-plug-smart-home-automation-device/), [Shelly Plug S](https://shelly.cloud/products/shelly-plug-s-smart-home-automation-device/)
   * Switch/lock/outlet/valve
   * power measurement
 * Shelly 2
   * Switch/lock/outlet
   * Stateless input
   * Garage door opener mode
 * [Shelly 2.5](https://shelly.cloud/products/shelly-25-smart-home-automation-relay/)
   * Switch/lock/outlet/valve
   * Stateless input
   * Garage door opener mode
   * Roller shutter mode
   * Power measurement
 * [Shelly i3](https://shelly.cloud/products/shelly-i3-smart-home-automation-device/)
   * Stateless input
 * [Shelly RGBW2](https://shelly.cloud/products/shelly-rgbw2-smart-home-automation-led-controller/)
   * RGB/RGBW mode only

Features that are not yet supported:
 * Shelly 1L, 2: power measurement
 * Cloud connections: no Shelly Cloud, no MQTT
 * Remote actions (web hooks)

Reverting to stock firmware is also supported [see here](Flashing#reverting-to-stock-firmware).

If you find a bug or would like to request a feature, please have a look at existing [issues](https://github.com/mongoose-os-apps/shelly-homekit/issues) and upvote or file a new one.

***

If you wish to support the project by donating:

[![Donate via PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=6KPSKWJDHVLB4)

## License

This firmware is free software and is distributed under [Apache 2.0 license](LICENSE).
