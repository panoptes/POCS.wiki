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

# Installing Python

Our primary programming language is python:

`sudo apt-get install python3`

## Installing pip

We use the pip package manager for python modules:

`sudo apt-get install python-pip`

After installing pip this way, I found it was woefully out of date (v1.0 instead of v1.5) and was missing features that we use, so I installed via an alternate route, described on the pip web page:
http://www.pip-installer.org/en/latest/installing.html

Now, I want to install pip for python3 and the default python is still 2.7 even after I installed version 3.2.  I can access v3.2 using the command `python3`, but I'd rather change the symlink `python` to point to v3.2 instead of v2.7.  To do that:

```
[ppb00] ~ > cd /usr/bin
[ppb00] /usr/bin > ls -l python*
lrwxrwxrwx 1 root root       9 Jan 13 14:01 python -> python2.7
lrwxrwxrwx 1 root root       9 Jan 13 14:01 python2 -> python2.7
-rwxr-xr-x 1 root root 2989496 Sep 26 10:29 python2.7
lrwxrwxrwx 1 root root       9 Apr 10  2013 python3 -> python3.2
lrwxrwxrwx 1 root root      11 Sep 25 08:23 python3.2 -> python3.2mu
-rwxr-xr-x 1 root root 2954048 Sep 25 08:23 python3.2mu
lrwxrwxrwx 1 root root      11 Apr 10  2013 python3mu -> python3.2mu
[ppb00] /usr/bin > sudo ln -s ./python3 ./python
[ppb00] /usr/bin > ls -l python*
lrwxrwxrwx 1 root root       9 Jan 15 14:06 python -> ./python3
lrwxrwxrwx 1 root root       9 Jan 13 14:01 python2 -> python2.7
-rwxr-xr-x 1 root root 2989496 Sep 26 10:29 python2.7
lrwxrwxrwx 1 root root       9 Apr 10  2013 python3 -> python3.2
lrwxrwxrwx 1 root root      11 Sep 25 08:23 python3.2 -> python3.2mu
-rwxr-xr-x 1 root root 2954048 Sep 25 08:23 python3.2mu
lrwxrwxrwx 1 root root      11 Apr 10  2013 python3mu -> python3.2mu
```

Now I'll go back to the instructions for installing pip (after cd'ing back in to my home directory).  First, I install setup tools (using wget to do the downloads via the command line):

`wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py`

`sudo python ez_setup.py`

Now, I install pip:

`wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py`

`sudo python get-pip.py`

I see from the output of this command that pip was installed to `/usr/local/bin` and the old version is still in `/usr/bin`, so I rename that one:

`sudo mv /usr/bin/pip /usr/bin/pip-old`

There are several versions of pip in `/usr/local/bin`:

```
[ppb00] ~ > cd /usr/local/bin/
[ppb00] /usr/local/bin > ls -l pip*
-rwxr-xr-x 1 root root 275 Jan 15 14:10 pip
-rwxr-xr-x 1 root root 277 Jan 15 14:10 pip3
-rwxr-xr-x 1 root root 281 Jan 15 14:10 pip3.2
```

We could install pip for python2.7 by invoking the get-pip.py script with the `python2` command, but I won't bother to avoid confusion.

## Installing Python Modules With pip

Modules to Install:
* numpy
* matplotlib
* astropy
* pyephem
* pyserial
* virtualenv

### numpy

`sudo pip install numpy`

Failed with an error saying I needed to install `python-dev`, so:

`sudo apt-get install python3-dev`

`sudo pip install numpy`

### matplotlib

`sudo pip install matplotlib`

This failed with an error `gcc: error trying to exec 'cc1plus': execvp: No such file or directory`.  The matplotlib web page suggests using apt-get, but that will install for python2 not python3.  I am going to try installing the matplotlib dependencies, then try with pip again:




