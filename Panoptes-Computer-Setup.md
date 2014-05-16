These are instructions for setting up a computer for a Panoptes baseline unit.  These are being done on an ITX form factor computer with an Intel Atom processor.

Olivier Guyon has the instructions for an install of Ubuntu 12.04 LTS on the machine.

# Overview

Important Software to Install:
* openssh-server
* screen
* git
* python3
* pip
* SExtractor
* SCAMP
* SWarp

Optional Software:
* tcsh
* emacs-nox


# Using apt-get and aptitude

We will use apt-get as the package manager to install software.  First do:

`sudo apt-get update`

This updates the apt-get package lists.

Now upgrade the existing packages:

`sudo apt-get upgrade`

The aptitude program uses apt-get, but gives us a somewhat improved interface, so we will use that in this guide (though you can use apt-get if you prefer).

`sudo apt-get install aptitude`

## SSH Server

I now want to enable remote access to the machine via ssh.  While ssh client exists, no `sshd` seems to be available.  I want to install `sshd`.

`sudo aptitude search ssh`

Based on the results listed, I installed openssh-server which contains sshd:

`sudo aptitude install openssh-server`

## git

We use git for version control:

`sudo aptitude install git`

## Other Useful Utilities

I also installed the screen utility which we find useful:

`sudo aptitude install screen`

I personally prefer the tcsh shell and the emacs text editor (I chose the -nox option because I don't need GUI, just terminal support) for my own use so I installed those

`sudo aptitude install tcsh`

`sudo aptitude install emacs23-nox`

# Installing Python

Our primary programming language is python:

`sudo aptitude install python3`

## Installing pip

We use the pip package manager for python modules.

In the past, I have found the pip installed via apt-get/aptitude woefully out of date (v1.0 instead of v1.5) and was missing features that we use, so I will install via an alternate route, described on the pip web page:
http://www.pip-installer.org/en/latest/installing.html

First, I install setup tools (using wget to do the downloads via the command line):

`wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py`

Now, since I want to install pip for python3 and the default python is still 2.7 even after I installed version 3.2.  I can access v3.2 using the command `python3`

`sudo python3 ez_setup.py`

Now, I install pip:

`wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py`

`sudo python3 get-pip.py`

There are several versions of pip in `/usr/local/bin` e.g.:

```
[ppb00] ~ > cd /usr/local/bin/
[ppb00] /usr/local/bin > ls -l pip*
-rwxr-xr-x 1 root root 275 Jan 15 14:10 pip
-rwxr-xr-x 1 root root 277 Jan 15 14:10 pip3
-rwxr-xr-x 1 root root 281 Jan 15 14:10 pip3.2
```

We could install pip for python2.7 by invoking the get-pip.py script with the `python2` command, but I won't bother.  We will explicitly invoke pip3 from now on (this is the same as invoking pip3.2, or pip3.x if you have a different version of python3 on your system).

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

`sudo pip3 install numpy`

### matplotlib

Matplotlib requires dateutil and pyparsing and some of the matplotlib backends require tk and cairo:

`sudo pip3 install python-dateutil`

`sudo pip3 install pyparsing`

`sudo aptitude install libcairo-dev`

Installing tk seems to depend on the version of ubuntu used.  Under ubuntu 12.04 LTS we installed it via pip:

`sudo pip3 install tk`

Under lubuntu 14.04 LTS, we used aptitude:

`sudo aptitude install tk tk-dev`

The matplotlib install failed with an error that I googled and found we needed g++:

`sudo aptitude install g++`

`sudo pip3 install matplotlib`

For the install on ubuntu 12.04 LTS, the install of matplotlib failed, but I noticed that pip wants to install matplotlib v1.1.1 which is out of date.  At the time of this writing, the most recent stable version is 1.3.1 according to http://matplotlib.org/downloads.html.  After a bit of searching, I found a way to force pip to install this more recent version:

`sudo pip3 install -f https://downloads.sourceforge.net/project/matplotlib/matplotlib/matplotlib-1.3.1/matplotlib-1.3.1.tar.gz matplotlib`

This was unnecessary on lubuntu 14.04 LTS.

### Install Astropy, pyephem, pyserial

`sudo pip3 install astropy`

`sudo pip3 install ephem`

`sudo pip3 install pyserial`

# Astromatic software (SExtractor, SCAMP, SWarp)

## SExtractor

It looks like sextractor and swarp are available via aptitude, but it is not clear they are up to date, so we will install manually.  

We need gunzip to unzip the packages we download:

`sudo aptitude install gunzip`

Also, fftw and atlas are requirements:

`sudo aptitude install fftw3 fftw3-dev`

`sudo aptitude install libatlas-base-dev libatlas-dev`

Download the latest version of sextractor (which is 2.8.6 at the time of this writing):

`wget http://www.astromatic.net/download/sextractor/sextractor-2.8.6.tar.gz`

`gunzip sextractor-2.8.6.tar.gz`

`tar -xvf sextractor-2.8.6.tar`

`cd sextractor-2.8.6`

Note:  Initially `./configure` failed and the solution was to specify paths:

`./configure --with-atlas=/usr/lib/atlas-base --with-atlas-incdir=/usr/include/atlas --with-fftw=/usr/lib --with-fftw-incdir=/usr/include`

`make`

`sudo make install`

## SCAMP

In addition to fftw and atlas, SCAMP requires CDSclient and PLPlot:

`wget http://cdsarc.u-strasbg.fr/ftp/pub/sw/cdsclient.tar.gz`

`gunzip cdsclient.tar.gz`

`tar -xvf cdsclient.tar`

`cd cdsclient-3.72/`

`./configure`

`make`

`sudo make install`

Install PLPlot with aptitude:

`sudo aptitude install libplplot-dev`

Get the latest version of SCAMP from the astromatic web site:

`wget http://www.astromatic.net/download/scamp/scamp-1.7.0.tar.gz`

`gunzip scamp-1.7.0.tar.gz`

`tar -xvf scamp-1.7.0.tar`

`cd scamp-1.7.0`

`./configure --enable-threads --with-atlas=/usr/lib/atlas-base --with-atlas-incdir=/usr/include/atlas --with-fftw=/usr/lib --with-fftw-incdir=/usr/include --with-plplot=/usr/lib --with-plplot-incdir=/usr/include`

`make`

`sudo make install`

## SWarp

`wget http://www.astromatic.net/download/swarp/swarp-2.19.1.tar.gz`

`gunzip swarp-2.19.1.tar.gz`

`tar -xvf swarp-2.19.1.tar`

`cd swarp-2.19.1`

`./configure --enable-threads`

`make`

`sudo make install`

# Astrometry.net

The astrometry.net software has several optional dependencies which allow it to make plots.  Please consult the install instructions with astrometry.net for more detailed instructions.  Some of the dependencies were already installed, so I skipped them.  This is what worked on our system:

`sudo aptitude install netpbm libnetpbm10 libnetpbm10-dev`

`sudo aptitude install libjpeg-dev`

`sudo aptitude install python-numpy python-pyfits `

Note: this installs numpy and pyfits for the system python (python2.7, not the python3 we are using).

`sudo aptitude install cfitsio-dev`

Now we can install astrometry.net software:

`wget http://www.astrometry.net/downloads/astrometry.net-0.46.tar.gz`

`gunzip astrometry.net-0.46.tar.gz`

`tar -xvf astrometry.net-0.46.tar`

`cd astrometry.net-0.46`

`make`

`make extra`

`sudo make install`

Note that the `solve-field` executable is now in `/usr/local/astrometry/bin/solve-field` and is not necessarily in your path.  Add `/usr/local/astrometry/bin` to your path if you want it to be in your path.

## Astrometry.net indicies

There are several options for index files for the astrometry.net solver.  Based on a note on the web page indicating that they are better for wide field images, we choose the index files from:  http://broiler.astrometry.net/~dstn/4100/

To get them:

`cd /usr/local/astrometry/data/`

`sudo wget -A fits -m -l 1 -nd http://broiler.astrometry.net/~dstn/4100/`

This will get all fits files from the directory.

# Ardunio IDE

In principle, this is not strictly required on the computer to operate Panoptes, but since you have to program the arduino boards from some computer, we'll include the software install here.

We will install the ardunio software in the bin director for the current user.  Note you make have to `mkdir ~/bin` if it does not exist.

`cd ~/bin`

Grab the latest version of the arduino IDE from the arduino web page:

`wget http://downloads.arduino.cc/arduino-1.5.5-linux64.tgz`

`gunzip arduino-1.5.5-linux64.tgz`

`tar -xvf arduino-1.5.5-linux64.tar`

The arduino executable can now be accessed at `~/bin/arduino-1.5.5/arduino`.

# libgphoto2

`sudo aptitude install libgphoto2-2 libgphoto2-2-dev`

`sudo aptitude install gphoto2`