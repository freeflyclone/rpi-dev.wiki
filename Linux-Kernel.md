We'll start by cloning the Linux kernel from [kernel.org](https://www.kernel.org/):

Remember to 

    source cross

as your first step.

    cd $RPDD/linux
    git clone --depth 1 -b v4.10-rc8 \
    git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git \
    kernel
    make install

This will build the *zImage* file, and install the necessary target files in /tftpboot.  You should now be ready to try and boot your system.
