[[/resources/HomeKit-Settings.jpg]]

This is where you a setup the HomeKit setup code, one needs to be configured before you can add the device to HomeKit. Pick any code.

 * Some obvious combinations like 111-11-111 are explicitly disallowed by Apple and will not be accepted.
 * Note that code is not stored on the device in plain text and it is not possible to read what the current setting is.


***


* Paired: Gives the status if the device has been paired successfully to HomeKit.
* Provisioned: If the paring code has been setup successfully and linked to your HomeKit setup.
* Connection: Is split into 3 sections
  1. number of waiting connections HomeKit has requested, but the connection has not yet been established.
  2. active number of HomeKit connections the has (1 connection is required per iOS/tvOS/HomePod OS/macOS device).
  3. max number of connections that the device can accept.
* Setup code: this is the code needed when adding to HomeKit.
