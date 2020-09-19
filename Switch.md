[[/resources/Switch-Settings.jpg]]

***

Status: shows the status of the output relay (On / Off)
Button: turns the relay ON or OFF.
Name: name of the switch relay in HomeKit.
  * only used if your device has multiple switches, or you enable "Detached" mode.
  * when adding a device with. single relay (Shelly1) the hostname is used as the switch name. (this could be changed in future versions)

HAP Type: allows you to choose the type of accessory you would like to be shown in HomeKit.
  * Disabled: Hides the switch from HomeKit.
  * Switch: Shown as a switch in HomeKit.
  * Outlet: Shown as an outlet in HomeKit.
  * Lock: Shown as a lock in HomeKit.

Input Mode: allows you to choose what type of physical switch that will be controlling the relay.
  * Momentary: push button that is only engaged while it is being depressed.
  * Toggle: always relates the relay state to the power state ON or OFF coming from the switch. This works the same way for 1, 2 or 3 switches in a hallway. When you switch the shelly via the home app or automations, it may not be in sync with the switch state any more and then you have to press the switch two times to switch the relay again.
  * Edge: means that the relay changes its state every time when the switch also changes. It doesn’t matter if the switch is on or off, it will also toggle the relay state. That’s a good mode if you want to use a wall switch and automations / home app without the effect mentioned above.
  * Detached: the relay will be detached from the physical switch.

Initial state: how the relay acts upon power up or reboot.
  * Off: is in OFF position.
  * On: is in ON position
  * Last: returns to the same position before power was lost or rebooted.
  * Input: whatever the physical switch set too.

Auto off: Toggle to enable or disable auto off, when enabled this will automatically turn off the relay after a user set period of time.

Auto off delay: the delay time before the relay turns off, format is D:HH:MM:SS.sss
  * D: is the number of days
  * HH: is the numbers of hours
  * MM: is number of minutes.
  * SS: is the number of seconds
  * sss: is the number of milliseconds.

