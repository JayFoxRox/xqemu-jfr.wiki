..Doc is WIP..

# Introduction
There is a virtual FATX blockdriver in xqemu now.
It is similar to the existing vVFAT blockdriver which has been present in QEMU since 2004.

It allows you to use your host filesystem within your emulated Xbox. That not only makes it possible to easily create a copy of your actual Xbox Filesystem, but also to create Memory-Units to easily transfer files to your Xbox without FTP.
Furthermore the approach can be used to inspect the filesystem operations during runtime to aid in debugging the emulator.

So far, the virtual Filesystem is read-only.

The code was written from scratch by Jannik Vogel (JayFoxRox) for his bachelor thesis.
A detailed description of FATX, the concept and a basic overview of the code can be found in the bachelor thesis.

## vFATX
vFATX is responsible for providing a single FATX partition within the guest.
It can be used stand-alone to emulate virtual Memory-Units.

### Options

* dir: "Host directory to map to the vfatx device"
* size: "Virtual partition size"
* sector_size: "Set vfatx device sector size"
* sectors_per_cluster: "Set fatx sectors per cluster"
* volume_name: "Set fatx volume name"
* volume_id: "Set fatx volume id"
* prediction: "Optimize by predicting the next file"
* keep_file: "Optimize by keeping the current file opened"
* compress: "Enable compression of delta"
* fragmentation: "Set fatx fragmentation per thousand"

## Xbox-HDD
The standard way to create a virtual FATX partition is through Xbox-HDD which is responsible for creating the layout which is present on Xbox Harddisks.

### Options

* size: "Virtual disk size"
* dir: "Directory to use as root"
* dca: "Path for the disk config area"
* x: "Path for partition X"
* y: "Path for partition Y"
* z: "Path for partition Z"
* c: "Path for partition C"
* e: "Path for partition E"
* f: "Path for partition F"
* g: "Path for partition G"

# Usage examples

Both drivers can be used using the protocol syntax: -drive driver=vfatx,<options>
Alternatively the short syntax can be used: -hda fatx:<dir>,<options>

**Creating an Xbox Memory-Unit (MU)**
FIXME

**Creating an image**
FIXME