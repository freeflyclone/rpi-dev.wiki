A Linux system requires a root file system to be useful.  It doesn't have to be big, and it can exist only in RAM.  Here we build an initial RAM disk for the root file system.  It will be loaded by U-Boot as part the kernel boot sequence.

### Build

    cd $RPDD/linux/initramfs
    ./mkrootfs

If all goes well, you'll find *uInitrd* in the current directory.  This is a U-Boot RAMDisk image, adn you can confirm this with:

    file uInitrd

You should see something similiar to: (the timestamp and CRC numbers will be different)

*uInitrd: u-boot legacy uImage, uInitrd, Linux/ARM, RAMDisk Image (Not compressed), 1403392 bytes, Sat Feb 18 21:58:32 2017, Load Address: 0x00000000, Entry Point: 0x00000000, Header CRC: 0x0413A368, Data CRC: 0x44A13616*

