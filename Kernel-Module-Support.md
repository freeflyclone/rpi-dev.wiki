The default build for BusyBox provides kernel module support, however kernel modules must be configured in the kernel. Use *menuconfig* to enable it. It's on the first page of *menuconfig*.  For *bcm2835_defconfig*, no modules are enabed by default.

For starters, let's try SPI driver as module.  In *menuconfig* (after *make bcm2835_defconfig*) : go to *Device Drivers > SPI support* and enable *BCM2835 SPI controller* and *BCM2835 SPI auxiliary controller* as modules.  Exit *menuconfig* and confirm saving the changes.

Then:

    make -j12 zImage dtbs modules

You should end up with 2 .ko modules, *drivers/spi/spi-bcm2835.ko* and *drivers/spi/spi-bcm2835aux.ko*.
