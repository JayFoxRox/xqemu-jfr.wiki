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
  * Not working, hangs on black screen with garbage at bottom (unsupported format maybe?)

* Engimah Video Mode Switchdisc (?-Homebrew)
  * Works
  * Even supports USB forwarding the Gamepad - xpad driver probably?

# Games

* AMF Bowling 2004
  * Shows splash screen and intro movies, also demo mode has shown at least once
  * Regression since somewhere around 2b47531fa40353176c9cdf316ab4e28ea6300b05 or just extremly unstable?

* Rollercoaster Tycoon
  * Works using hack once you are stuck on a black screen:
    * 0x39e2cb compares a value at 0x83bf4810 to zero and it's 3 in our case.
    * `set *(int*)$ebx = 0` get's the job done.
    * Also accepts input in main menu (which is black and white :P) but hangs frequently
  * Crashes on splash screen > 99% of all times but sometimes goes to menu or demo mode [not sure]

* Smashing Drive
  * Works fine, no known problems?
  * "Broken" graphics on x200t (seems to be hardware/driver issue, works fine with MESA software rendering)

* Sonic Heroes *E3 Demo*
  * Shows splash screen and loading screen, crashes then?

* Super Mario War 1.8 (?-Homebrew)
  * Seems to work fine if we hack around mipmapping