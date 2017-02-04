The rpi has a somewhat complicated boot sequence that depends on some closed-source binary blobs from Broadcom.  These are what we're referring to by *firmware*.  The Raspberry Pi Foundation maintains a repository on GitHub for these files.

For this procedure we'll be downloading ALL the firmware, but only utilizing just enough to get U-Boot running.

Start by cloning the repository:

    git clone https://github.com/raspberrypi/firmware

If it's not still mounted, install the SD card prepared in step 1: of this guide.  On Ubuntu 16.04, the system auto mounts the device as /media/*user*/boot (if you assigned the recommended partition volume name).  For example, in my case I end up with /media/evan/boot .

    cp firmware/boot/{bootcode.bin,start.elf} /media/evan/boot

It may be necessary to preface the command with *sudo* on other systems:

    sudo cp firmware/boot/{start.elf,bootcode.bin} /media/evan/boot

With those files installed, it's time to add a very minimal config.txt:

    cat > /media/evan/boot/config.txt << EOF
    kernel=u-boot.bin
    enable_uart=1
    EOF

The *kernel=u-boot.bin* line tells the bootloader what file to load, and *enable_uart=1* enables the UART for the serial console that will be used to talk to U-Boot.

We're now poised to install U-Boot as the 3rd stage boot loader.  See step 3: for details.