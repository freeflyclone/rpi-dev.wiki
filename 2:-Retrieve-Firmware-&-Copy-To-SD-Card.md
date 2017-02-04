The rpi has a somewhat complicated boot sequence that depends on some closed-source binary blobs from Broadcom.  These are what we're referring to by *firmware*.  The Raspberry Pi Foundation maintains a repository on GitHub for these files.

For this procedure we'll be downloading ALL the firmware, but only utilizing just enough to get U-Boot running.

Start by cloning the repository:

    git clone https://github.com/raspberrypi/firmware

If it's not still mounted, install the SD card prepared in step 1: of this guide.  On Ubuntu 16.04, the system auto mounts the device as /media/*user*/boot (if you assigned the recommended partition volume name).  For example, in my case I end up with /media/evan/boot .

    cp firmware/boot/{start.elf,bootcode.bin} /media/evan/boot


