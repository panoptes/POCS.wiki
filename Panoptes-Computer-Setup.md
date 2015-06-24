# Overview
These are instructions for setting up the computer software for a PANOPTES baseline unit. Current implementation is on an Intel NUC although POCS should be hardware agnostic.

## Base OS Install

We use [Ubuntu Desktop 15.04](http://www.ubuntu.com/desktop) for the OS. Perform a default installation.

When it asks to set up a user, you are free to provide any info you want for the computer name, but please make the following username:

**Username:** panoptes

## Initial Steps
The following steps are done in the Terminal.


#### System Update
The first thing to do after a base install is perform a system update, make sure `aptitude` and `openssh-server` is installed for remote access, and then reboot the system to make sure it is all working. We use aptitude for package management as it is a little easier than `apt-get`.

    # Update packages
    sudo apt-get update
    sudo apt-get install aptitude

    # Install OpenSSH
    sudo aptitude install openssh-server
    
    # Install some essentials for building modules
    sudo aptitude install build-essential

    # Upgrade system
    sudo aptitude full-upgrade

    # Reboot for fun
    sudo reboot

#### Python
We use the Anaconda Scientific Python distribution to handle all the Python installs and keep us up-to-date. This installs for an individual user and will not interfere with the OS Python. Make sure you install as the `panoptes` user. Python 3.4 installer link given below but may need to check [Anaconda website](http://continuum.io/downloads#py34).

    # This is ~300 MB so may take a while to download
    wget https://3230d63b5fc54e62148e-c95ac804525aac4b6dba79b00b39d1d3.ssl.cf1.rackcdn.com/Anaconda3-2.2.0-Linux-x86_64.sh

    # After download, install with following command, choosing default options except the very
    # last option, and say 'yes' to whether you want to append to your .bashrc
    bash Anaconda3-2.2.0-Linux-x86_64.sh

#### Update Anaconda
Make sure you are using the Python distribution from Anaconda by typing `python -V` and making sure it says something like `Python 3.4.3 :: Anaconda 2.2.0 (64-bit)`. If you added the line to your .bashrc script you may need to login or `source ~/.bashrc`

    # Update the anaconda distribution
    conda update conda

#### Additional Python Modules
There are a few modules that don't come with Anaconda that we want to install using `pip`. 

    pip install pyephem # Star positions
    pip install pyserial # Serial communication

#### Additional Software
Install the following additional software:

    sudo aptitude install git htop

##### gphoto2
gphoto2 is lagging way behind in the repos for Ubuntu. Fortunately, there is an easy-to-use update script located [here](https://github.com/gonzalo/gphoto2-updater) but you can just run the following command:

    wget https://raw.githubusercontent.com/gonzalo/gphoto2-updater/master/gphoto2-updater.sh && chmod +x gphoto2-updater.sh && sudo ./gphoto2-updater.sh

---

### Under Construction Below

---

#### Astronomy Software

##### SExtractor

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

##### SCAMP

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

##### SWarp

`wget http://www.astromatic.net/download/swarp/swarp-2.19.1.tar.gz`

`gunzip swarp-2.19.1.tar.gz`

`tar -xvf swarp-2.19.1.tar`

`cd swarp-2.19.1`

`./configure --enable-threads`

`make`

`sudo make install`

#### Astrometry.net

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

##### Astrometry.net indicies

There are several options for index files for the astrometry.net solver.  Based on a note on the web page indicating that they are better for wide field images, we choose the index files from:  http://broiler.astrometry.net/~dstn/4100/

To get them:

`cd /usr/local/astrometry/data/`

`sudo wget -A fits -m -l 1 -nd http://broiler.astrometry.net/~dstn/4100/`

This will get all fits files from the directory.

#### Ardunio IDE

In principle, this is not strictly required on the computer to operate Panoptes, but since you have to program the arduino boards from some computer, we'll include the software install here.

We will install the ardunio software in the bin director for the current user.  Note you make have to `mkdir ~/bin` if it does not exist.

`cd ~/bin`

Grab the latest version of the arduino IDE from the arduino web page:

`wget http://downloads.arduino.cc/arduino-1.5.5-linux64.tgz`

`gunzip arduino-1.5.5-linux64.tgz`

`tar -xvf arduino-1.5.5-linux64.tar`

The arduino executable can now be accessed at `~/bin/arduino-1.5.5/arduino`.