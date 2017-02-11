[Das U-Boot](http://www.denx.de/wiki/U-Boot) (aka U-Boot) is a widely used open-source boot loader.  We'll be using it as a 3rd stage bootloader on the rpi.

You can clone the source repository from the original, or for convenience I've already cloned it [here](https://github.com/freeflyclone/u-boot.git)

Or you can copy & paste the following:

    git clone https://github.com/freeflyclone/u-boot.git

With that done, cd into the newly created u-boot directory and generate a default configuration:

    cd u-boot
    CROSS_COMPILE=arm-linux-gnueabihf- make rpi_3_32b_defconfig

The above command creates a *.config* file with default settings for the rpi 3.  However, later on we'll be using the new U-Boot feature for uImage files known as Flattened Image Tree, or *FIT*, and this is not configured by default in *.config*.  We'll now run

    CROSS_COMPILE=arm-linux-gnueabihf- make menuconfig

and interactively configure U-Boot for FIT image files.  When you run the above command, you should see something similiar to the following... (if you've ever configured a Linux kernel, this should look familiar)

![3-57.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/3-57.png)

Use the down arrow key and highlight the *Boot images --->* line:

![4-56.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/4-56.png)

Press **Enter**:

![6-10.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/6-10.png)

Enable *Support Flattened Image Tree* by pressing **space** bar:

![6-46.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/6-46.png)

With the additional menu items now present, use the down arrow key to highlight the *Show verbose messages when FIT images fail* entry and press **space** bar:

![7-08.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/7-08.png)

Use the right arrow key to select *Exit* on the bottom menu and press **Enter**:

![7-25.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/7-25.png)

Use the right arrow again to select *Exit* again on the bottom menu and press **Enter**:

![7-57.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/7-57.png)

When the confirmation dialog appears:

![8-32.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/8-32.png)

Highlight *Yes* with the arrow keys (if necessary) and press **Enter**.

U-Boot is now configured to support FIT images on the target.  This will be handy as we progress toward embedded Linux for the rpi.  Now that it's configured, it's time to build U-Boot.

    CROSS_COMPILE=arm-linux-gnueabihf- make -j8

You may want to change (or simply remove) the -j8 option for the second command, depending on your host machine.  After a relatively brief build, you should find *u-boot.bin*.  Assuming that's the case then copy the *u-boot.bin* to the SD card from the previous steps:

    cp u-boot.bin /media/$USER/boot

-or-

    sudo cp u-boot.bin /media/$USER/boot

-or-

    sudo mount /dev/sdf1 /mnt
    sudo cp u-boot.bin /mnt
    sudo umount /mnt

