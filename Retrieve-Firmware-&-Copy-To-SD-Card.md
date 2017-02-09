The rpi has a somewhat complicated boot sequence that depends on some closed-source binary blobs from Broadcom.  These are what I'm referring to as *firmware*.  The Raspberry Pi Foundation maintains a repository on GitHub for these files.

The boot process begins with the GPU in control, loading the 1st stage bootloader from ROM. The 1st stage bootloader  reads the SD card, loads the 2nd stage booloader *bootcode.bin* into the L2 cache, and runs it.  The 2nd stage bootloader reads *start.elf*, which in turn reads *config.txt* and loads (by default) *kernel.img*.  (or *kernel7.img* for the rpi 3)

For this procedure we'll be downloading ALL the firmware, but only utilizing just enough to get a 3rd stage bootloader, *U-Boot*, running.  We'll use *config.txt* to change the name of the file that *start.elf* will load, substituting the 3rd stage bootloader, *u-boot.bin* for *kernel.img*

Start by cloning the firmware repository:

    git clone https://github.com/raspberrypi/firmware

If it's not still mounted, install the SD card prepared in the [[SD Card Setup|SD Card Setup]] section of this guide.  On Ubuntu 16.04, the XFCE file manager (Thunar) auto mounts the device as /media/$USER/boot (if you assigned the recommended partition volume name), when you click on the volume label in Thunar.

### XFCE/Thunar auto mount instructions

    cp firmware/boot/{bootcode.bin,start.elf} /media/$USER/boot

It may be necessary to preface the command with *sudo* on other systems:

    sudo cp firmware/boot/{start.elf,bootcode.bin} /media/$USER/boot

With those files installed, it's time to add a very minimal config.txt:

    cat > /media/$USER/boot/config.txt << EOF
    kernel=u-boot.bin
    enable_uart=1
    EOF

### /mnt alternative

    sudo mount /dev/sdf1 /mnt ;# be sure to specify *your* device
    sudo cp firmware/boot/{start.elf,bootcode.bin} /mnt
    cat << EOF | sudo tee /mnt/config.txt
    kernel=u-boot.bin
    enable_uart=1
    EOF
    sudo umount /mnt

The *kernel=u-boot.bin* line tells the bootloader what file to load, and *enable_uart=1* enables the UART for the serial console that will be used to talk to U-Boot.

We're now poised to install U-Boot as the 3rd stage boot loader.  See [[Retrieve, Build and Install U-Boot|Retrieve, Build and Install U-Boot]] for details.