### Introduction

While it's possible to do cross-compiling for rpi development on Windows and/or Mac OS X, this guide focuses exclusively on Linux.

### Machine Configuration

If you're like me, you don't like to wait.  I've built a DIY 4Ghz, Core i7 machine with an Asus motherboard, 32GB of RAM, several large SSD drives, a few larger spinny disk drives, and an NVidia GTX 980 GPU.  It may not be the latest and greatest, but it's certainly fast enough for me.  The only reason I'm mentioning it is so you'll have an idea of what I mean when I say I don't like to wait.  I run 4 monitors because I like screen real estate.  Also, I like OpenGL.  A lot.

I have configured a triple-boot setup on separate SSD drives, so switching operating systems is painless as can be.  Virtual machines don't work for me as I also like my OpenGL to run natively.

### Linux Distribution

There are obviously many to choose from.  This guide is based on using 64-bit Ubuntu 16.04. While not strictly required, it's just easier to be Debian based, as the Raspberry Pi Foundation has chosen Debian as their base distribution.  I'm using a straight out of the box Ubuntu 16.04 64-bit Desktop with very little customization.

I run XFCE4 for my desktop environment.  It's nice and simple, I've been using it for years and I've adapted to how it works.  I also use Windows a great deal, I find XFCE close enough that I'm fluent in either one and can switch easily between them.

### Tools

I try to keep the list of tools I need to an absolute minimum, but these days it's getting harder to keep it simple.  Doing embedded systems development in the modern era requires knowledge of a wide variety of architectures.  Using Linux is the only way to keep it sane.

* #### Compilers
* #### IDE's