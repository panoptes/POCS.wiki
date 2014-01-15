These are instructions for setting up a computer for a Panoptes baseline unit.  These are being done on an ITX form factor computer with an Intel Atom processor.

Olivier Guyon has the instructions for an install of Ubuntu 12.04 LTS on the machine.

## Installing necessary software

We will use apt-get as the package manager to install software.  First do:

`sudo apt-get update`

This updates the apt-get package lists.

`sudo apt-get upgrade`

This updates the software on the machine.

I now want to enable remote access to the machine via ssh.  While ssh client exists, no `sshd` seems to be available.  I want to install `sshd`.

`apt-cache search sshd`

