[[/resources/Switch-Settings.png]]

***

**Status:** Toggle button controls the relay ON or OOFF.

**Power:** Shows the current / total used power usages.

**Name:** name of the switch relay in HomeKit.
  * only used if your device has multiple switches, or you enable "Detached" mode.
  * when adding a device with a single relay (Shelly1) the hostname is used as the switch name. (this could be changed in future versions)

**HAP Type:** allows you to choose the type of accessory you would like to be shown in HomeKit.
  * _Disabled:_ Hides the switch from HomeKit.
  * _Switch:_ Shown as a switch in HomeKit.
  * _Outlet:_ Shown as an outlet in HomeKit.
  * _Lock:_ Shown as a lock in HomeKit.
  * Valve:_ Shown as a water Valve in HomeKit (other options available in 'Valve Type'.

**Valve Type:** allows you to choose the type of water accessory you would like to be shown in HomeKit (this is only avaible when HAP Type is set to 'Valve').
  * _Generic Valve:_ Shown as a garden tap in HomeKit.
  * _Irrigation:_ Shown as a Sprinkler Irrigation in HomeKit.
  * _Shower Head:_ Shown as an Bathroom Shower in HomeKit.
  * _Water Faucet:_ Shown as an Kitchen Tap / Faucet in HomeKit.

**Input Mode:** allows you to choose how the input associated with the switch will be controlling the relay (this is not present on devices like Plugs, that have no external input control).
  * _Momentary:_ push button that is only engaged while it is being depressed. The relay state changes once per press.
  * _Toggle:_ always relates the relay state to the power state ON or OFF coming from the switch. This works the same way for 1, 2 or 3 switches in a hallway. When you switch the Shelly via the home app or automations, it may not be in sync with the switch state any more and then you have to press the switch two times to switch the relay again.
  * _Edge:_ means that the relay changes its state every time when the switch also changes. It doesn’t matter if the switch is on or off, it will also toggle the relay state. That’s a good mode if you want to use a wall switch and automations / home app without the effect mentioned above.
  * _Detached:_ will not affect the output in any way and will instead the input will be disassociated from the relay, goto to "Input1" / "Input2" to configure it.
  * _Activation:_ any input turns "ON" and resets Auto OFF timer.

**Inverted Input:** This swaps the input method from Closed circuit to OPEN, and Open circuit to CLOSED..

**Initial state:** how the relay acts upon power up or reboot.
  * _Off:_ is in OFF position.
  * _On:_ is in ON position
  * _Last:_ returns to the same position before power was lost or rebooted.
  * _Input:_ whatever the physical switch is set to.

**Auto off:** Toggle to enable or disable auto off, when enabled this will automatically turn off the relay after a user set period of time.

  When Input Mode is Momentary:
  * _Short Press:_ Turns on the relay and activates the auto off.
  * _Long Press:_ Turns on the relay, but bypasses the auto off, for this action only.

**Auto off delay:** the delay time before the relay turns off, format is D:HH:MM:SS.sss
  * _D:_ is the number of days
  * _HH:_ is the numbers of hours
  * _MM:_ is number of minutes.
  * _SS:_ is the number of seconds
  * _sss:_ is the number of milliseconds.

**State LED:** Turns On / Off the LED Status indicator on the device.

**[Save]** button: saves settings.

***

## Detached Input

When "Detached" mode is enabled you should see a new section called "Input 1", you will see this new section for each switch you enable "Detached" mode for. To use "Detached" mode we recommend using a Momentary type physical switch.

[[/resources/Detatched-Input.png]]

**Name:** name of the switch relay in HomeKit.

**HAP Type:** allows you to choose the type of accessory you would like to be shown in HomeKit.
  * _Stateless Switch:_ will be shown as a stateless switch accessory in HomeKit.
  * _Motion Sensor:_ will be shown as a motion sensor accessory in HomeKit
  * _Occupancy Sensor:_ will be shown as a occupancy sensor accessory in HomeKit
  * _Contact Sensor:_ will be shown as a contact sensor accessory in HomeKit
  * _Doorbell:_ will be shown as a doorbell accessory in HomeKit

**Input Mode:** allows you to choose how the input associated with the switch will be controlling the stateless button in HomeKit (only shown when HAP Type for Stateless Switch).
  * _Momentary:_ the stateless button is actioned once per press.
  * _Toggle, on = off = single press:_ generate short press on each switch change, whether it's off -> on or on -> off.
  * _Toggle, on = single, off = double:_ generate single press for off -> on transition and double press for on -> off transition.

**Inverted Input:** This swaps the input method to Closed circuit to OPEN, and Open circuit to CLOSED.

**Input Mode:** Choose what type of sensor you will be using (this is only shown when HAP Type is Montion Sensor, Occupancy Sensor, Contact Sensor and Doorbell).
  * _Level:_
  * _Pulse:_

**Last Event:** Shows the time when the event was last actioned and what type of event (this is only shown when HAP Type is Stateless Switch).

**Status:** Shows the last status on the accessory.

**[Save]** button: saves settings.