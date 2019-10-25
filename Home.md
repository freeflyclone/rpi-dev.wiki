## RPI Development Setup

Setting up a Raspberry Pi 3 for embedded linux or RTOS development isn't so hard after all. This is a guide to getting set up, starting from scratch.  Topics covered are presented sequentially, in the suggested order of completion.

### Prerequisites
* [[Assumptions|Assumptions]]
* [[Linux Host|Linux Host]]
* [[Default Environment Variables|Default Environment Variables]]

### Phase One: - U-Boot Install

* [[SD Card Setup|SD Card Setup]] - Use linux commands to prepare the rpi boot media.
* [[Retrieve, Build and Install U-Boot|Retrieve, Build and Install U-Boot]] - Get U-Boot source, compile it and copy to the SD card.
* [[Retrieve Firmware & Copy To SD Card|Retrieve Firmware & Copy To SD Card]] - Put the correct files in place for the rpi boot ROM.
* [[Verify & Test|Verify & Test]] - Check the SD *boot* partition, connect a TTL serial cable, and boot into U-Boot.

### Phase Two: - Host Setup

* [[Build Machine|Build Machine]] - Install packages for cross compiling.
* [[TFTP Server|TFTP Server]] - Install & configure TFTP server to supply bootable files.
* [[NFS Server|NFS Server]] - Install NFS Server for networked filesystem support.

### Phase Three: - Inital Target Setup
* [[BusyBox|Busybox]] - Build and install BusyBox for the target.
* [[Initial Ramdisk|Initial Ramdisk]] - Create a minimal root filesystem for Busybox.
* [[Linux Kernel|Linux Kernel]] - Install the Linux kernel source code and build the kernel.

### Notes, Work In Progress, Etc
* [[Kernel Module Support|Kernel Module Support]]