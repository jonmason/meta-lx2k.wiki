I ordered the following:
2x Samsung 32GB DDR4 2666MHz RAM Memory Module for Laptop Computers (260 Pin SODIMM, 1.2V) M471A4G43MB1 1x CORSAIR AX Series, AX760, 760 Watt, 80+ Platinum Certified, Fully Modular Power Supply (I actually already had this laying around) 1x NZXT H200 - Mini-ITX PC Gaming Case - Tempered Glass Panel - All-Steel Construction - Enhanced Cable Management System - Water Cooling Ready - Black/Red

Also, you will need 1 microSD card to flash with the firmware.  The image is tiny (<50M).
I sloppily made a Yocto layer to build the SD card image (and bootable Linux image).  It can be found at https://github.com/jonmason/meta-lx2k
I can send you a known working image for the SD card, if you want.

If you have a 3D printer, I designed a backplate for it
https://www.thingiverse.com/thing:3994271

There is a mailing list for it.  It's at http://lists.infradead.org/mailman/listinfo/honeycomb-users

Other things of note, I believe there is still an errata on the internal 1G ethernet.  So, I m using an Intel e1000e NIC I had laying around.  I haven't messed with the 10G SFP+ slots (it's on my todo list).  Also, I put a Samsung NVME drive in there to test with.  It works and I am booting from it, with the SW I made with Yocto.  I was about to run some benchmarks on it, but got pulled into other things.  Also, the little CPU fan is annoyingly loud.  I think there is an errata where it only runs a full speed.  I've tried to find alternatives, but the space available is too small for Intel/AMD CPU coolers.
