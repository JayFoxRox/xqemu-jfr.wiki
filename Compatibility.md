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

* OXM Demo Menu (Not sure which version)
  * Hangs on loading screen

# Tools

* DVD2XBox (?-Homebrew)
  * Not working, hangs on black screen with garbage at bottom (unsupported format maybe?)

* Engimah Video Mode Switchdisc (?-Homebrew)
  * Works
  * Even supports USB forwarding the Gamepad - xpad driver probably?

# Games

* 4x4 Evo 2
  * Shows logos and goes to menu
  * Menu works but scaling problems at some point and missing 3D?
  * Goes ingame but lot's of graphical issues, broken textures?

* AMF Bowling 2004
  * Shows splash screen and intro movies, also demo mode has shown at least once
  * Regression since somewhere around 2b47531fa40353176c9cdf316ab4e28ea6300b05 or just extremly unstable?

* Conker Live and Reloaded (Demo)
  * Black screen, font's bad and font rendering ignored?! (checked in apitrace)
  * Doesn't seem to respond to input
  * If nothing is pressed it will show the intro/attract movie which can be stopped using buttons

* Forza (Demo)
  * Hangs in some loop, you can fake the test and it will continue
  * Shows Warning message with spinning clock, more DSP issues after that

* Munchs Oddysee (Demo)
  * DSP Issue: (gdb) set *(int*)($eax+0x10)=0x0
  * Assert 0 after that, too lazy to retry

* Rollercoaster Tycoon
  * Works using hack once you are stuck on a black screen:
    * 0x39e2cb compares a value at 0x83bf4810 to zero and it's 3 in our case.
    * `set *(int*)$ebx = 0` get's the job done.
    * Also accepts input in main menu (which is black and white :P) but hangs frequently
  * Crashes on splash screen > 99% of all times but sometimes goes to menu or demo mode [not sure]

* Smashing Drive
  * Works fine, no known problems?
  * "Broken" graphics on x200t (seems to be hardware/driver issue, works fine with MESA software rendering)

* Sonic Heroes (E3 Demo)
  * Shows splash screen and loading screen, crashes then?
  * Stage select sees to look fine too (Confirm on actual xbox?)
  * Will actually go ingame but crash after a while, rendering broken and also uses clip_x / clip_y

* Super Mario War 1.8 (?-Homebrew)
  * Seems to work fine if we hack around mipmapping

* Tony Hawks Pro Skater 2X (Demo)
  * Hangs in various loops, patching them with nop won't help

* Wreckless (Demo)
  * Title screen texture in memory but never displayed
  * Shows "DEMO" text in lower right and slowly "blurs in" some yellow lines from bottom and right screen border
  * Textures uploaded fine, seems to render to 512x384
  * Uses LAUNCH_PROGRAM which is probably why everything is broken