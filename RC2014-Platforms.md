# Classic RC2014

## 512K RAM/ROM configuration
Required
- Z80 CPU card
- 512K RAM/ROM card
- IDE CF card (or you can recompile for the PPIDE card)
- Standard SIO or ACIA
- CTC and/or RTC

The recommended configuration is to use a CTC. Without a CTC there is no timer tick and the kernel must read the RTC a lot in order to keep any semblance of control. A CTC is also required for fair multitasking to occur.

Due to the lack of proper interrupt mode 2 support the CTC must be jumpered to chain CTC2 into CTC3. CTC 0 and 1 are free for serial port clock generation. The alternative SC110 board cannot be used as a Fuzix timer unless you feel like soldering a jumper wire. This is true for all the CTC using ports.

A second SIO card can be used to get four serial ports if desired.

## 'Classic' configuration
Required
- Z80 CPU card
- 64K RAM
- Banked ROM
- IDE CF card
- Standard SIO or ACIA
- CTC or RTC

This requires the core of the OS image is burned into EPROM instead of the boot monitor and CP/M support. It's not a sensible Fuzix configuration. It was done to prove it was possible.
 
## SC108/SC114
Required
- SC108 CPU/RAM/ROM card
- IDE CF card
- Standard SIO or ACIA
- CTC or RTC

The SC108 ROM lacks the necessary support to use the upper 64K bank. A small ROM patch is included with the Fuzix sources to address this limit. The platform only has 128K of RAM so while fine for single user isn't as fast as the 512K RAM/ROM set up nor suitable for running things in the background. The SC114 ROM does include the needed routines.

## T68KRC
Required
- T68KRC

This should work with the current Tiny68K kernel. No specific support is present for any RC2014 add in cards at this point.

## Z80SBC64 / Z80MB64
Required
- SBC64/MB64 CPU/RAM/ROM/IDE CF card
- CTC

The onboard serial port is fully supported. An additional SIO card can also be added.
