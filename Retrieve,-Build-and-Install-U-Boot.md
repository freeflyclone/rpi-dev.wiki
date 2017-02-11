[Das U-Boot](http://www.denx.de/wiki/U-Boot) (aka U-Boot) is a widely used open-source boot loader.  We'll be using it as a 3rd stage bootloader on the rpi.

You can clone the source repository from the original, or for convenience I've already cloned it [here](https://github.com/freeflyclone/u-boot.git)

Or you can copy & paste the following:

    git clone https://github.com/freeflyclone/u-boot.git

With that done, cd into the newly created u-boot directory and generate a default configuration:

    cd u-boot

We'll want the new U-Boot Flattened Image Tree (*FIT*) support, which is not part of the rpi defconfig file, so let's add it:

    echo CONFIG_FIT=y >> configs/rpi_3_32b_defconfig

Note that the above only needs to be done once.  If you see a warning similar to:

    *arch/../configs/rpi_3_32b_defconfig:28:warning: override: reassigning to symbol FIT*

it means that there is more than one occurence of *CONFIG_FIT=y* in the configs/rpi_3_32b_defconfig file.  It's a warning so you can ignore it, or fix it by editing the file.  Whatever the final value of *CONFIG_FIT* is will be the value that U-Boot builds with.  On with configuration and building:

    CROSS_COMPILE=arm-linux-gnueabihf- make rpi_3_32b_defconfig
    CROSS_COMPILE=arm-linux-gnueabihf- make -j8

You may want to change (or simply remove) the -j8 option for the second command, depending on your host machine.  After a relatively brief build, you should find *u-boot.bin*.  Assuming that's the case then copy the *u-boot.bin* to the SD card from the previous steps:

    cp u-boot.bin /media/$USER/boot

-or-

    sudo cp u-boot.bin /media/$USER/boot

-or-

    sudo mount /dev/sdf1 /mnt
    sudo cp u-boot.bin /mnt
    sudo umount /mnt

