# Generic

* Most graphics are broken
* Everything is slow
* Missing Audio
* Missing Network
* Missing a lot of additional hardware

# Bios

* 3944_1M.bin
  * USB / XID not working

* Complex_4627.bin (Hack)
  * Works?

* Cromwell (Homebrew)
  * Works, but uses PIO mode on NV2A which we don't support yet, so crashes on boot

# Dashboards

* Microsoft Dashboards are considered to be part of the bios, see list above

* Evox-3935 (XDK-Homebrew)
  * Works, but slow and 3D effect is broken

# Tools

* DVD2XBox (?-Homebrew)
  * Not working

* Engimah Video Mode Switchdisc (?-Homebrew)
  * Works
  * Graphical issue if we don't always forcefully reupload from the CPU, probably timing problems?
  * Even supports USB forwarding the Gamepad - xpad driver probably?

# Games

* AMF Bowling 2004
  * Shows splash screen and intro movies [very slow though]

* Rollercoaster Tycoon
  * Works using hack once you are stuck on a black screen:
    * 0x39e2cb compares a value at 0x83bf4810 to zero and it's 3 in our case.
    * `set *(int*)$ebx = 0` get's the job done.
    * Also accepts input in main menu (which is black and white :P) but hangs frequently
  * Crashes on splash screen > 99% of all times but sometimes goes to menu or demo mode [not sure]

* Smashing Drive
  * Works fine, no known problems?

* Super Mario War 1.8 (?-Homebrew)
  * Seems to work fine if we hack around mipmapping
  * Colors are wrong?