This will be a cross compiling session, so execute the following:  (See the **Scripts** section of [[Build Machine|Build Machine]] for reference)

    source cross

before you begin configuration or compiling.

### Download

    wget https://busybox.net/downloads/busybox-1.26.2.tar.bz2 -O $HOME/Downloads/busybox-1.26.2.tar.bz2

You may choose a different version in the above command if you want to. The commands that follow will be based on the above Busybox package version.

### Configure

    cd $RPDD/linux
    tar xf $HOME/Downloads/busybox-1.26.2.tar.bz2
    cd busybox-1.26.2
    make defconfig

This will configure busybox for dynamic linking with GLIBC.  We want static linking to eliminate all external shared libraries.  To do that run:

    make menuconfig

and under the *Busybox Settings ---> --- Build Options* enable *Build BusyBox as a static binary (no shared libs)*  Exit menuconfig, choosing *Yes* at the confirmation dialog to save the setting.

### Build

With configuration complete build Busybox with:

    make -j12

Change the -j12 to whatever number makes sense for your machine.  (Maybe just eliminate it altogether)  When the build is complete you should find a statically linked binary in the busybox-1.26.2 directory.  Verify that with:

    file busybox

and you should see:

*busybox: ELF 32-bit LSB executable, ARM, EABI5 version 1 (GNU/Linux), statically linked, for GNU/Linux 3.2.0, BuildID[sha1]=5fe0820e07ef11dc578da8a633bd0fa1dcacb511, stripped*

Finally, copy that executable to the initramfs folder with:

    mkdir -p ../initramfs/rootfs/bin && cp busybox "$_"

This completes the build of Busybox.

    