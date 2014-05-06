# The xbox boot process

Read about it here: http://hackspot.net/XboxBlog/?p=1
Basicly execution flow is:

MCPX -> 2BL -> XBOXKRNL.EXE

* MCPX contains secret key to decrypt 2BL (key_2bl)
* 2BL contains secret key to decrypt and run XBOXKRNL.EXE (key_xboxkrnl)

# Problem: Dumping the actual MCPX

Dumping the actual MCPX in software is still not possible.
The 2BL is only in memory before the xboxkrnl.exe has been initialized. So homebrew is not able to dump it as it's encrypted with a key only to be found in the MCPX and (sometimes?) the 2BL itself.
So if xbox owners want to use xqemu they should first create a private dump of their xbox code and use our custom HLE.

# Solution: MCPX / 2BL HLE

Here is what the HLE has to do:

* MCPX stuff (bootrom-mcpx-hle.c)
  * Switch to 32 bit mode and use GDT from MCPX rom
  * Run X-code [0xFF000080]
  * Setup MTRR with EXIT OP1
  * IF RC4 Key given THEN
    * Extract 2bl from flash if an RC4 key is given
  * ELSE
    * Go to 2bl HLE
* 2BL stuff (Original 2BL also does memtest) [bootrom-2bl-hle.c]
  * Disable MCPX rom
  * Stop SMC timeout
  * Setup RAM slew [where do we get the table from?]
  * Setup LDT bus
  * Setup USB
  * IF RC4 Key given THEN
    * Decrypt kernel from flash
    * Extract kernel
  * ELSE
    * Load kernel to 0x80010000
    * Data section of kernel should be loaded from flash (0-0x200-0x6000) to wherever the datapointer points.. then again to kernel
* Start kernel:
  * OptionalHeader.AddressOfEntryPoint(bldrargs,keys)
    * Arguments can be anywhere because they will be copied from kernel..
    * keys (EEPROM+CERT) = from keys.bin
    * bldrargs = qemu option, 64 byte char array (zero terminated?)

## (Proposed) QEMU Command line

Additional option for -machine:

* "mcpx_revision=" this will also be requested by some original X-Codes.
* "xmode=" so the HLE knows which X-Code interpreter to use

(Sorted from least accurate to most accurate emulation):

MCPX HLE -> 2BL HLE -> Kernel from xboxkrnl.exe image:
```
-bootrom:revision=C03:kernel=xboxkrnl.exe:keys=keys.bin:argument="/SHADOW"
```

Same as above but different way to pass arguments:
```
-bootrom:kernel=xboxkrnl.exe:key_eeprom=00112233445566770011223344556677:key_cert=00112233445566770011223344556677:argument="/SHADOW"
```

MCPX HLE -> partial 2BL HLE -> kernel from flash image:
```
-bootrom:key_xboxkrnl=00112233445566770011223344556677:argument="/SHADOW"
```

partial MCPX HLE -> 2BL from flash image:
```
-bootrom:key_2bl=00112233445566770011223344556677
```

MCPX from MCPX image:
```
-bootrom=mcpx.bin
```
