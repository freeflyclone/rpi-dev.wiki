### Verification

If you've made it this far, examine your SD card *boot* partition with:

    ls -l /media/$USER/boot

-or-

    sudo mount /dev/sdf1 /mnt
    ls -l /mnt
    sudo umount /mnt

You should see something very much like:

    total 3170
    -rw-r--r-- 1 $USER $USER   50192 Feb  4 16:23 bootcode.bin
    -rw-r--r-- 1 $USER $USER      32 Feb  4 16:23 config.txt
    -rw-r--r-- 1 $USER $USER 2830532 Feb  4 16:23 start.elf
    -rw-r--r-- 1 $USER $USER  358888 Feb  4 16:54 u-boot.bin

where $USER will be your user name.  If that is the case, proceed to Testing.  If not, retrace your steps and try again.

### Testing

You'll need to have a TTL Serial cable attached to the rpi GPIO pins for the UART.  Check out [this link](https://pinout.xyz/pinout/uart#) for a handy connection diagram.  Also, [Adafruit](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/overview) has a nice tutorial that will provide enough detail.

Install a terminal emulator and configure it for 115200, 8 bits, no parity, no flow control.  Minicom works well for this:

    sudo apt-get install minicom
    sudo minicom -D /dev/ttyUSB0

or whatever port your console cable shows up on.

It's moment of truth time.  With everything connected, and minicom running, power up the rpi by plugging in it's USB power cable to a suitable power source.  In mere moments you should see something quite similar to:

    U-Boot 2017.03-rc1-00043-g0ff27d4 (Feb 04 2017 - 16:46:46 -0800)

    DRAM:  128 MiB
    RPI 3 Model B (0xa22082)
    MMC:   bcm2835_sdhci: 0
    reading uboot.env

    ** Unable to read "uboot.env" from mmc0:1 **
    Using default environment

    In:    serial
    Out:   lcd
    Err:   lcd
    Net:   Net Initialization Skipped
    No ethernet found.
    starting USB...
    USB0:   Core Release: 2.80a
    scanning bus 0 for devices... 3 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
       scanning usb for ethernet devices... 1 Ethernet Device(s) found
    Hit any key to stop autoboot:  0 
    U-Boot>   

You'll need to press a key in quickly to prevent U-Boot from beginning it's auto boot sequence.

If you see the above, congratulations!  You're on your way to genuine embedded linux, RTOS and/or bare metal programming on the Raspberry Pi.



    