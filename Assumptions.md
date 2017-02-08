It is assumed that you, the reader, are familiar enough with Linux, C/C++, GCC, binutils, etc. to understand what is meant by those terms.  If that's not you, this guide may not be so useful.

You don't necessarily need to know these things in depth, but I'll assume you've written the classic *hello world* program in C under Linux at the very least.

You'll need to know what *sudo* is and how to set your login up to allow you to use it, what a file system is, what NFS is and what TFTP is.

You should know how to cope with what happens when some command I've used here isn't installed on your machine.  While I've tried to be diligent about documenting **everything** I've done along the way,  I'm only human and sometimes I forget to write a step down.

With that in mind, using a Debian based Linux distribution is highly recommended. Whenever I've stumbled accross a command that wasn't installed, *sudo apt* (or *apt-get*) *install* <*package*> has been the solution.  I'm sure the Red Hat distributions have the equivalent functionality.  However I'm less familiar with those.