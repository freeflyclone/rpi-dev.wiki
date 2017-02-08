To prepare an SD card, either a standard size or a microSD, an SD->USB reader is quite handy.  Regardless of how the SD card is attached, it should show up as */dev/sdX*, where X will depend on your system and the number of drives you have installed.  In my case, it shows up as */dev/sdf*, and that is reflected in the following.  As an aid in finding yours, try the following:

    lsblk

**IMPORTANT: Substitute the correct letter for your system**  You can corrupt your system if you fail to do so.

Assuming a brand new SD card, the following sequence will set up a boot partition.  The *cfdisk* program is interactive, and that makes it harder to accidentally screw the pooch.  There's ample opportunity to catch the fact that you may have specified the wrong disk before harm can be done.  On my machine I did the following:

    sudo cfdisk /dev/sdf

which leads to the opening menu of cfdisk:

![cfdisk1.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/cfdisk1.png)

Pressing **Return** activates the *New* command, where you can specify the size of the new partition:

![cfdisk2.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/cfdisk2.png)

I chose 16M (M means megabytes), and pressed **Enter (or Return)**:

![cfdisk3.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/cfdisk3.png)

Pressing return again sets the type of the partition according to the highlighted menu choice, in this case *primary*:

![cfdisk4.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/cfdisk4.png)

Now that partition (primary) has been specified, the next step specifies the filesystem type.  Pressing **T** (or moving the cursor to the *Type* menu with the arrow keys) brings up the *Select Partition Type* menu:

![cfdisk5.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/cfdisk5.png)

Use the up/down arrow keys to scroll to the *W95 FAT32 (LBA)* :

![cfdisk6.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/cfdisk6.png)

Press **Enter** to select:

![cfdisk7.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/cfdisk7.png)

It is now time to write the partition to the device, and *cfdisk* won't let you do that by pressing **W**, so you must use the arrow keys to move the cursor to the *Write* menu item:

![cfdisk8.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/cfdisk8.png)

Pressing **Enter** takes you to a confirmation dialog:

![cfdisk9.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/cfdisk9.png)

You must type *yes*, then press **Enter** to actually write the partidion to the device:

![cfdisk10.png](https://github.com/freeflyclone/rpi-dev/blob/master/doc/cfdisk10.png)

Press **Enter** to quit *cfdisk*.  Your SD card has now been partitioned!  The next step is to initialize the file system on the partition:

    sudo mkfs.vfat /dev/sdf1

will initialize the file system to FAT32, which the firmware bootloader in the rpi ROM knows how to read.  The final step, optional but recommended, is to assign a volume name to the new partition:

    sudo fatlabel /dev/sdf1 boot

Congratulations if you've made it this far.  You now have an SD card that the rpi can boot from.  But we still need to load the actual boot files.  That's the next step in this guide.

