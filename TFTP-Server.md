### Server Setup - tftp server

Ensure you have the necessary packages installed to run *tftpd*:

    sudo apt-get install xinetd tftpd tftp

Execute the following to install a service for *tftpd* in the xinetd configuration:

    sudo tee /etc/xinetd.d/tftp > /dev/null << EOF
    service tftp
    {
        protocol        = udp
        port            = 69
        socket_type     = dgram
        wait            = yes
        user            = nobody
        server          = /usr/sbin/in.tftpd
        server_args     = /tftpboot
        disable         = no
    }
    EOF

With the service installed, create a folder to match *server_args* in the above service description:

    sudo mkdir /tftpboot
    sudo chmod -R 777 /tftpboot
    sudo chown -R nobody:nogroup /tftpboot

This folder will be used by the NFS server for file sharing and network-booting clients.  Next, restart the *xinetd* service:

    sudo /etc/init.d/xinetd restart
    
Create a sample file for testing the server:

    echo This is readme.txt from the tftp server > /tftpboot/readme.txt

Verify that the tftpd server is working:

    tftp localhost

Since tftp is interactive, you'll receive a prompt *tftp>*
The following commands should be issued to that prompt:

    get readme.txt
    quit

If all went well, the *readme.txt* will be in your local directory where you invoked __tftp__ from.  It may be necessary to add port 69 to your firewall's list of allowed ports, if you're running one.

Be advised that there is no security with tftp.  It is left as an exercise to the reader to secure it if need be.
