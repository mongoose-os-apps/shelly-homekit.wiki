# Open Source Apple HomeKit Firmware for Shelly Devices

This firmware exposes Shelly devices as Apple HomeKit accessories.

Firmware is compatible with stock and can be uploaded via OTA (Watch a 2 minute [video](https://www.youtube.com/watch?v=BZc-kp4dDRw)), for more info take a look at the flashing wiki [here](https://github.com/mongoose-os-apps/shelly-homekit/wiki/Flashing#updating-from-stock-firmware).

Summary of supported devices and features

## Supported devices and features

### Gen 3 Devices

Shelly1Gen3 devices are supported but can only be flashed with the HomeKit firmware if they have the stock firmware version 1.7.5.  

This firmware is available to download here:  

https://rojer.me/files/shelly/stock/1.7.5/S1G3.zip.

I've found that the best way to add a new Shelly1Gen3 to my HomeKit is to use the Shelly App and add it to my Shelly account via Bluetooth.  You can then use the Shelly App to get it to connect to your preferred WiFi network.  Once an new device is on my WiFi, I also use the Shelly App to update (or revert) it to firmware version 1.7.5 by uploading the file above in the firmware setting page of the device's preferences menu.

### Plus devices

|                                            |[+1]|[+1PM]|[+2PM]|+i4 [AC]/[DC]|[+Plug S]
|-                                           |-   |-     |-     |-            |-     
|Switch & Co.<sup>1</sup>                    |✓   |✓     |✓     |✗            |✓     
|Stateless Input<sup>2</sup>                 |✓   |✓     |✓     |✓            |✗    
|Sensors<sup>3</sup>                         |✓   |✓     |✓     |✓            |✗     
|Garage door opener                          |✓   |✓     |✓     |✗            |✗     
|Roller shutter mode                         |✗   |✗     |✓     |✗            |✗     
|Power measurement                           |✗   |✓     |✓     |✗            |✓     
|Temperature/Humidity measurement<sup>4</sup>|✓   |✓     |✓     |✓            |✗     

### Pro devices

Currently not supported.

### Gen 1 switches

||[1]|1PM|[1L]|[Plug]|[PlugS]|2|2.5|i3|[UNI]|
|-|-|-|-|-|-|-|-|-|-|
|Switch & Co.<sup>1</sup>|✓|✓|✓|✓|✓|✓|✓|✗|✓|
|Stateless Input<sup>2</sup>|✓|✓|✓|✗|✗|✓|✓|✓|✓|
|Sensors<sup>3</sup>|✓|✓|✓|✗|✗|✓|✓|✓|✓|
|Temperature/Humidity measurement|✓<sup>4</sup>|✓<sup>4</sup>|✗|✗|✗|✗|✗|✗|-|
|Garage door opener|✓|✓|✗|✗|✗|✓|✓|✗|✓|
|Roller shutter mode|✗|✗|✗|✗|✗|✗|✓|✗|✗|
|Power measurement|✗|✓|-|✓|✓|✗|✓|✗|✗|

### Gen 1 light bulbs / led strips

||[Duo]|[Duo RGBW]|[Vintage]|[RGBW2]|
|-|-|-|-|-|
|Brightness control|✓|✓|✓|✓|
|CCT|✓|✗|✗|✓|
|RGB(W)|✗|✓|✗|✓|
|Power measurement|-|-|-|-|

_Notes:_  
_✓: supported_  
_-: possible but not supported yet_  
_✗: not possible_  
_1: includes lock, outlet and valve_  
_2: includes doorbell_  
_3: includes motion, occupancy, contact, smoke, leak_  
_4: with [Sensor AddOn/Shelly Plus AddOn](https://shop.shelly.cloud/temperature-sensor-addon-for-shelly-1-1pm-wifi-smart-home-automation#312)_ and DS18B20 sensor(s) or DHT sensor


Features that are not yet supported:
 * Cloud connections: no Shelly Cloud, no MQTT
 * Remote actions (web hooks)
 * Valve with timer support

Reverting to stock firmware is also supported [see here](Flashing#reverting-to-stock-firmware).

If you find a bug or would like to request a feature, please have a look at existing [issues](https://github.com/mongoose-os-apps/shelly-homekit/issues) and upvote or file a new one.


## License

This firmware is free software and is distributed under [Apache 2.0 license](LICENSE).

[1]: https://www.shelly.cloud/en/products/shop/1xs1
[+1]: https://www.shelly.cloud/en/products/shop/shelly-plus-1
[+1PM]: https://www.shelly.cloud/en/products/shop/shelly-plus-1-pm-2-pack/shelly-plus-1-pm
[+2PM]: https://www.shelly.cloud/en/products/shop/shelly-plus-2-pm
[+Plug S]: https://www.shelly.cloud/en/products/shop/shelly-plus-plug-s
[1L]: https://www.shelly.cloud/en/products/shop/shelly-1l
[Plug]: https://www.shelly.cloud/en/products/shop/1xplug
[PlugS]: https://www.shelly.cloud/en/products/shop/shelly-plug-s
[AC]: https://www.shelly.cloud/en-de/products/product-overview/splusi4x1
[DC]: https://www.shelly.cloud/en-de/products/product-overview/shelly-plus-i4-dc
[UNI]: https://www.shelly.cloud/en/products/shop/shelly-uni-1
[RGBW2]: https://www.shelly.cloud/en/products/shop/shelly-rgbw2-1
[Duo RGBW]: https://www.shelly.cloud/en/search?query=%22Shelly+Duo+-+RGBW%22
[Duo]: https://www.shelly.cloud/en/search?query=%22Shelly+Duo%22
[Vintage]: https://www.shelly.cloud/en/search?query=vintage