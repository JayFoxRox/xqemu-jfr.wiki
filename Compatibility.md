# Generic

* Most graphics are broken
* Everything is slow
* Missing Audio
* Missing Network
* Missing a lot of additional hardware

# Bios


## Microsoft bios
<img src="http://jannikvogel.de/screenshots/1401405195-2.jpg" width="200px">

* 3944_1M.bin
  * USB / XID not working

* Complex_4627.bin (Hack)
  * Works?

## Cromwell / Linux (Homebrew)
<img src="http://i.imgur.com/8jDl3.png" width="200px">
  * Works, but uses PIO mode on NV2A which we don't support yet, so crashes on boot

# Dashboards

## Microsoft Dashboard

<img src="http://jannikvogel.de/screenshots/1401563175-2.jpg" width="200px">
* Unknown version
  * Currently broken

## Evox-3935 (XDK-Homebrew)
<img src="http://jannikvogel.de/screenshots/1401662021-2.jpg" width="200px">
  * Works, but slow and 3D effect is broken

## OXM Demo Menu (Not sure which version)
  * Hangs on loading screen

# Tools

## DVD2XBox (?-Homebrew)
  * Not working, hangs on black screen with garbage at bottom (unsupported format maybe?)

## Engimah Video Mode Switchdisc (?-Homebrew)
<img src="http://jannikvogel.de/screenshots/1401658619-2.jpg" width="200px">
<img src="http://jannikvogel.de/screenshots/1401658629-2.jpg" width="200px">
<img src="http://jannikvogel.de/screenshots/1401658624-2.jpg" width="200px">
  * Works
  * Even supports USB forwarding the Gamepad - xpad driver probably?

# Games

## 4x4 Evo 2
<img src="http://jannikvogel.de/screenshots/1401594677-2.jpg" width="200px">
<img src="http://jannikvogel.de/screenshots/1401634578-2.jpg" width="200px">
  * Shows logos and goes to menu
  * Menu works but scaling problems at some point and missing 3D?
  * Goes ingame but lot's of graphical issues, broken textures?

## AMF Bowling 2004
  * Shows splash screen and intro movies, also demo mode has shown at least once
  * Regression since somewhere around 2b47531fa40353176c9cdf316ab4e28ea6300b05 or just extremly unstable?

## Conker Live and Reloaded (Demo)
<img src="http://jannikvogel.de/screenshots/1401657805-2.jpg" width="200px">
  * DSP hang, but after skipping that:
  * Black screen (lots of INLINE_ARRAY), font's bad and font rendering ignored?! (checked in apitrace)
  * Doesn't seem to respond to input
  * If nothing is pressed it will show the intro/attract movie which can be stopped using buttons

## Dave Mirra Freestyle BMX 2 (Demo)
<img src="http://jannikvogel.de/screenshots/1401645354-2.jpg" width="200px">
  * Shows loading screen which is animated, but will not finish loading (or it takes longer than 5 minutes)

## Forza (Demo)
<img src="http://jannikvogel.de/screenshots/1401581468-2.jpg" width="200px">
  * Hangs in some loop, you can fake the test and it will continue
  * Shows Warning message with spinning clock, more DSP issues after that

## Oddworld: Munch's Oddysee (Demo)
  * DSP Issue: (gdb) set *(int*)($eax+0x10)=0x0
  * Assert 0 after that, too lazy to retry

## Rollercoaster Tycoon
<img src="http://i.imgur.com/v9Jh9Zu.png" width="200px">
  * Works using hack once you are stuck on a black screen:
    * 0x39e2cb compares a value at 0x83bf4810 to zero and it's 3 in our case.
    * `set *(int*)$ebx = 0` get's the job done.
    * Also accepts input in main menu (which is black and white :P) but hangs frequently
  * Crashes on splash screen > 99% of all times but sometimes goes to menu or demo mode [not sure]

## Smashing Drive
<img src="http://i.imgur.com/WI8pQCt.png" width="200px">
<img src="http://i.imgur.com/rBMey0J.png" width="200px">
  * Works fine, no known problems?
  * "Broken" graphics on x200t (seems to be hardware/driver issue, works fine with MESA software rendering)

## Sonic Heroes (E3 Demo)
<img src="http://jannikvogel.de/screenshots/1400892653-2.jpg" width="200px">
<img src="http://jannikvogel.de/screenshots/1401578218-2.jpg" width="200px">
  * Shows splash screen and loading screen, crashes then?
  * Stage select sees to look fine too (Confirm on actual xbox?)
  * Will actually go ingame but crash after a while, rendering broken and also uses clip_x / clip_y

## Super Mario War 1.8 (?-Homebrew)
<img src="http://jannikvogel.de/screenshots/1401660055-2.jpg" width="200px">
<img src="http://jannikvogel.de/screenshots/1401660085-2.jpg" width="200px">
<img src="http://jannikvogel.de/screenshots/1401660124-2.jpg" width="200px">
  * Seems to work fine if we hack around mipmapping

## Tony Hawks Pro Skater 2X (Demo)
  * Hangs in various loops, patching them with nop won't help

## Wreckless (Demo)
<img src="http://jannikvogel.de/screenshots/1401643851-2.jpg" width="200px">
<img src="http://jannikvogel.de/screenshots/1401639465-2.jpg" width="200px">
<img src="http://jannikvogel.de/screenshots/1401643969-2.jpg" width="200px">
  * Title screen and menu shown but too dark (probably fog related?)
  * Shows "DEMO" text in lower left during attract mode
  * Shows HUD ingame but everything is still too dark (fog related?)
  * For 3D parts yellow lines from bottom and right screen border will "blur in"
  * Textures uploaded fine, seems to render to 512x384
  * Uses LAUNCH_PROGRAM which is probably why 3D is broken?