### Host Selection
My development machine is a 4Ghz Core i7, with 32GB of RAM, 256GB of SSD and Ubuntu 16.04. It's a DIY machine, chosen to be the fastest possible for the lowest cost. The SSD really makes a difference, probably the most important single upgrade one can choose.  Ubuntu 16.04 is the Linux distro of choice, mostly because it uses GCC 5.4.  GCC 5 supports Unicode fully, and that was deemed important.

### Prerequisites

Ubuntu 16.04 comes well equipped as a cross-compiling host.  There are a few additional packages that need to be installed:

    sudo apt install minicom g++-arm-linux-gnueabihf 
    sudo apt install xinetd tftpd tftp nfs-kernel-server device-tree-compiler
    sudo apt install libncurses5-dev gawk
     
Depending on your particular 16.04 installation, some of these may already exist.

### Scripts

A few scripts will ease the task of cross compiling.  Regardless of where you choose to place them have these scripts available in your PATH environment variable. I typically choose $HOME/bin for such things.

Previous sections used *CROSS_COMPILE=arm-linux-gnueabihf-* and *ARCH=arm* on *make* command lines.  To avoid all that extra typing, a shell script can export those for you.  Execute this once for each terminal you intend to do cross compiling activities from:
 
    tee $HOME/bin/cross > /dev/null << EOF
    #!/bin/bash
    # execute this with "source cross" 
    export CROSS_COMPILE=arm-linux-gnueabihf-
    export ARCH=arm
    export KERNEL=kernel7
    EOF

