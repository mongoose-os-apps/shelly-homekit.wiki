# Open Source Apple HomeKit Firmware for Shelly Devices

This firmware exposes Shelly devices as Apple HomeKit accessories.

Firmware is compatible with stock and can be uploaded via OTA (Watch a 2 minute [video](https://www.youtube.com/watch?v=BZc-kp4dDRw)), for more info take a look at the flashing wiki [here](https://github.com/mongoose-os-apps/shelly-homekit/wiki/Flashing#updating-from-stock-firmware).

Reverting to stock firmware is also possible [see here](https://github.com/mongoose-os-apps/shelly-homekit/wiki/Flashing#reverting-to-stock-firmware).

Summary of supported devices and features

||[1]|[1PM]|[1L]|[Plug]|[PlugS]|2|[2.5]|[i3]|[RGBW2]|
|-|-|-|-|----|-----|-|---|--|-----|
|Switch & Co.|✓|✓|✓|✓|✓|✓|✓|✗|✗|
|Stateless Input|✓|✓|✓|✗|✗|✓|✓|✓|✓|
|Sensors|✓|✓|✓|✗|✗|✓|✓|✓|✓|
|Garage door opener|✓|✓|✗|✗|✗|✓|✓|✗|✗|
|Roller shutter mode|✗|✗|✗|✗|✗|✗|✓|✗|✗|
|Power measurement|✗|✓|-|✓|✓|✗|✓|✗|-|
|RGB(W)|✗|✗|✗|✗|✗|✗|✗|✗|✓|

_✓ supported, - possible but not supported yet, ✗ not possible_  
_Switch & Co. includes lock, outlet, valve_

Features that are not yet supported:
 * Cloud connections: no Shelly Cloud, no MQTT
 * Remote actions (web hooks)
 * Valve with timer support
 * Temprature addon

Reverting to stock firmware is also supported [see here](Flashing#reverting-to-stock-firmware).

If you find a bug or would like to request a feature, please have a look at existing [issues](https://github.com/mongoose-os-apps/shelly-homekit/issues) and upvote or file a new one.

***

If you wish to support the project by donating:

[![Donate via PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=6KPSKWJDHVLB4)

## License

This firmware is free software and is distributed under [Apache 2.0 license](LICENSE).
