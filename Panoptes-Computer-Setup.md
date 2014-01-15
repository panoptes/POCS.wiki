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

Based on the results listed, I installed opens-client which contains sshd

`sudo apt-get install openssh-server`

I also installed the screen utility which we find useful:

`sudo apt-get install screen`

I personally prefer the tcsh shell and the emacs text editor (I chose the -nox option because I don't need GUI, just terminal support) for my own use so I installed those

`sudo apt-get install tcsh`

`sudo apt-get install emacs23-nox`

We use git for version control:

`sudo apt-get install git`

Our primary programming language is python:

`sudo apt-get install python3`

We use the pip package manager for python modules:

`sudo apt-get install python-pip`

After installing pip this way, I found it was woefully out of date (v1.0 instead of v1.5) and was missing features that we use, so I installed via an alternate route, getting the source from the pip web page:

