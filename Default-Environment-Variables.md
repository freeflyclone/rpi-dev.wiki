Throughout this guide, some common directories and commands will be referred to via shell environment variables.  The idea is that if you have the same environment variables defined, you'll be able to copy & paste all of the commands found in this guide for your particular setup.  I'm keeping those to a minimum to avoid confusion, however a methodical approach yields repeatable results, and repeatable results make life easier.  I'm assuming Bash as the login shell throughout this guide.

    tee -a $HOME/.bashrc << EOF
    export RPDD=\$HOME/src/rpi/dev
    EOF
    source $HOME/.bashrc

Copy and paste the above commands in a terminal window to add the above to your environment variables.