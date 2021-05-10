### Server Setup - NFS

There's a great [guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-16-04) for setting up an NFS server written by [Melissa Anderson](https://www.digitalocean.com/community/users/melissaanderson) over at [DigitalOcean](https://www.digitalocean.com).  It's highly recommended! 

For the following procedures, it is assumed the the  _.local_ top-level is funtional according to  [RFC 6762](https://datatracker.ietf.org/doc/html/rfc6762) in your environment.

I'll be using **ubuntu** (host) and **rpi4-dev** (target) in the following examples, you may wish to change one or both to suit your situation.

Some useful bookmarks to that article:
* [Step 1 - Download and Installing the Components](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-16-04#step-1-%E2%80%94-downloading-and-installing-the-components)

The [TFTP Server](https://github.com/freeflyclone/rpi-dev/wiki/TFTP-Server) instructions set up /tftpboot specifically to be used by NFS as a shared folder, so you can skip Section 2.

* [Step 3 - Configuring the NFS exports on the host](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-16-04#step-3-%E2%80%94-configuring-the-nfs-exports-on-the-host-server)
* [Step 6 - Mounting the Directories on the Client](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-16-04#step-6-%E2%80%94-mounting-the-directories-on-the-client)

Use the following for mounting the NFS shares on a client:

    sudo mount ubuntu.local:/tftpboot /mnt/nfs

**Note on /etc/exports:**

The *hostname* portion of the client side of an entry, if specified as an IP address range, needs to be of the form xxx.xxx.xxx.0/24 if you're intent is to allow all machines on your subnet to access the given entry.  Failure to do this will result in *mount.nfs: access denied by server while mounting* on the client attempting the mount.

