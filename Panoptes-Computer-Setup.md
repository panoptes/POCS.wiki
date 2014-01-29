These are instructions for setting up a computer for a Panoptes baseline unit.  These are being done on an ITX form factor computer with an Intel Atom processor.

Olivier Guyon has the instructions for an install of Ubuntu 12.04 LTS on the machine.

# Overview

Important Software to Install:
* openssh-server
* screen
* git
* python3
* pip

Optional Software:
* tcsh
* emacs-nox


# Installing necessary software

We will use apt-get as the package manager to install software.  First do:

`sudo apt-get update`

This updates the apt-get package lists.

Now upgrade the existing packages:

`sudo apt-get upgrade`

Now install the aptitude package manager (I prefer the aptitude interface to apt-get, but this could all be done using apt-get if you prefer):

`apt-get install aptitude`

## Install SSH Server

I now want to enable remote access to the machine via ssh.  While ssh client exists, no `sshd` seems to be available.  I want to install `sshd`.

`sudo aptitude search ssh`

Based on the results listed, I installed openssh-server which contains sshd

`sudo aptitude install openssh-server`

## Install Other Useful Utilities

I also installed the screen utility which we find useful:

`sudo aptitude install screen`

I personally prefer the tcsh shell and the emacs text editor (I chose the -nox option because I don't need GUI, just terminal support) for my own use so I installed those

`sudo aptitude install tcsh`

`sudo aptitude install emacs23-nox`

We use git for version control:

`sudo aptitude install git`

# Installing Python

Our primary programming language is python:

`sudo aptitude install python3`

## Installing pip

We use the pip package manager for python modules.

In the past, I have found the pip installed via apt-get/aptitude woefully out of date (v1.0 instead of v1.5) and was missing features that we use, so I will install via an alternate route, described on the pip web page:
http://www.pip-installer.org/en/latest/installing.html

Now, I want to install pip for python3 and the default python is still 2.7 even after I installed version 3.2.  I can access v3.2 using the command `python3`

Now I'll go back to the instructions for installing pip.  First, I install setup tools (using wget to do the downloads via the command line):

`wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py`

`sudo python3 ez_setup.py`

Now, I install pip:

`wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py`

`sudo python3 get-pip.py`

There are several versions of pip in `/usr/local/bin`:

```
[ppb00] ~ > cd /usr/local/bin/
[ppb00] /usr/local/bin > ls -l pip*
-rwxr-xr-x 1 root root 275 Jan 15 14:10 pip
-rwxr-xr-x 1 root root 277 Jan 15 14:10 pip3
-rwxr-xr-x 1 root root 281 Jan 15 14:10 pip3.2
```

We could install pip for python2.7 by invoking the get-pip.py script with the `python2` command, but I won't bother to avoid confusion.  We will explicitly invoke pip3.2 from now on.

## Installing Python Modules With pip

Modules to Install:
* numpy
* matplotlib
* astropy
* pyephem
* pyserial
* virtualenv

### numpy

My first attempt to install `numpy` using pip failed with an error saying I needed to install `python-dev`, so:

`sudo aptitude install python3-dev`

`sudo pip3.2 install numpy`

### matplotlib

Matplotlib requires dateutil and pyparsing and some of the matplotlib backends require tk and cairo:

`sudo pip3.2 install python-dateutil`

`sudo pip3.2 install pyparsing`

`sudo aptitude install libcairo-dev`

`sudo pip3.2 install tk`

The matplotlib install failed with an error that I googled and found we needed g++:

`sudo aptitude install g++`

`sudo pip3.2 install matplotlib`

This install of matplotlib failed, but I noticed that pip wants to install matplotlib v1.1.1 which is out of date.  At the time of this writing, the most recent stable version is 1.3.1 according to http://matplotlib.org/downloads.html.  After a bit of searching, I found a way to force pip to install this more recent version:

`sudo pip3.2 install -f https://downloads.sourceforge.net/project/matplotlib/matplotlib/matplotlib-1.3.1/matplotlib-1.3.1.tar.gz matplotlib`

### Install Astropy, pyephem, pyserial

`sudo pip3.2 install astropy`

`sudo pip3.2 install ephem`

`sudo pip3.2 install pyserial`