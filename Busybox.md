This will be a cross compiling session, so execute the following 
(see the ###Scripts### section of [[Build Machine|Build Machine]] for reference)

    source cross

before you begin configuration or compiling.

###Download

    wget https://busybox.net/downloads/busybox-1.26.2.tar.bz2 -O $HOME/Downloads/busybox-1.26.2.tar.bz2

You may choose a different version in the above command if you want to. The commands that follow will be based on the above Busybox package version.

###Configure

    cd $RPDD/linux
    tar xf $HOME/Downloads/busybox-1.26.2.tar.bz2
    cd busybox-1.26.2
    make defconfig

###Build