# Generic

* Missing Audio
* Missing Network
* Missing a lot of additional hardware

# Bios

* most Graphics are broken

## 3944_1M.bin
* USB / XID not working

## Complex_4627.bin
* Works?

# Games

## Rollercoaster Tycoon
* Works using hack once you are stuck on a black screen:
  * 0x39e2cb compares a value at 0x83bf4810 to zero and it's 3 in our case.
  * `set *(int*)$ebx = 0` get's the job done.
  * Also accepts input in main menu (which is black and white :P) but hangs frequently

## Smashing Drive
* Works fine, no known problems?