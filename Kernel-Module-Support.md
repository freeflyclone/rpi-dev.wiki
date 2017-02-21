The default build for BusyBox provides kernel module support, however kernel modules must be configured in the kernel. Use *menuconfig* to enable it. It's on the first page of *menuconfig*.  For *bcm2835_defconfig*, no modules are enabed by default.

For starters, let's try SPI driver as module.  In *menuconfig* (after *make bcm2835_defconfig*) : go to *Device Drivers > SPI support* and enable *BCM2835 SPI controller* and *BCM2835 SPI auxiliary controller* as modules.  Exit *menuconfig* and confirm saving the changes.

Then:

    make -j12 zImage dtbs modules

You should end up with 2 .ko modules, *drivers/spi/spi-bcm2835.ko* and *drivers/spi/spi-bcm2835aux.ko*.

Modules initialization: the busybox way of loading modules is "do it yourself" in a startup script.  /etc/init.d contains startup scripts that are executed in numerical (sorted) order: *SNNxxxx* where *S* says it's a startup script, *NN* gives the order, and *xxx* is a name to help you remember what the script is for.

### Device Tree

Processing .dts files with #include requires the C preprocessor!

The default entries in *kernel/arch/arm/boot/dts/bcm283x.dtsi* have a *status = "disabled";* entry.  Changing that to *status = "okay";*  made the entries show up in /sys/devices/platform/soc/3f*.spi.  Hurray!

Rpi "config.txt" allows for loading of DT overlays.  I suspect that U-boot breaks that entirely, so I'll have to figure out something else.  Which for now is to just enable as in the above paragraph.