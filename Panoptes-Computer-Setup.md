# Overview
These are instructions for setting up the computer software for a PANOPTES baseline unit. Current implementation is on an Intel NUC although POCS should be hardware agnostic.

## Base OS Install

We use [Ubuntu Desktop 15.04](http://www.ubuntu.com/desktop) for the OS. Perform a default installation.

When it asks to set up a user, you are free to provide any info you want for the computer name, but please make the following username:

**Username:** panoptes

## Initial Steps
The following steps are done in a terminal. For Ubuntu, go to the system menu and type `byobu`, which is terminal with fancy features.


#### System Update
The first thing to do after a base install is perform a system update, make sure `aptitude` and `openssh-server` is installed for remote access, and then reboot the system to make sure it is all working. We use aptitude for package management as it is a little easier than `apt-get`.

```shell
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
```

#### Python
We use the Anaconda Scientific Python distribution to handle all the Python installs and keep us up-to-date. This installs for an individual user and will not interfere with the OS Python. Make sure you install as the `panoptes` user. Python 3.4 installer link given below but may need to check [Anaconda website](http://continuum.io/downloads#py34).

```shell
# This is ~300 MB so may take a while to download
wget https://3230d63b5fc54e62148e-c95ac804525aac4b6dba79b00b39d1d3.ssl.cf1.rackcdn.com/Anaconda3-2.2.0-Linux-x86_64.sh

# After download, install with following command, choosing default options except the very
# last option, and say 'yes' to whether you want to append to your .bashrc
bash Anaconda3-2.2.0-Linux-x86_64.sh
```

#### Update Anaconda
Make sure you are using the Python distribution from Anaconda by typing `python -V` and making sure it says something like `Python 3.4.3 :: Anaconda 2.2.0 (64-bit)`. If you added the line to your .bashrc script you may need to login or `source ~/.bashrc`

```shell
# Update the anaconda distribution
conda update conda
```

#### Additional Python Modules
There are a few modules that don't come with Anaconda that we want to install using `pip`. 

```shell
pip install pyephem # Star positions
pip install pyserial # Serial communication
```

#### Additional Software
Install the following additional software:

```shell
sudo aptitude install git htop
```

##### gphoto2
gphoto2 is lagging way behind in the repos for Ubuntu. Fortunately, there is an easy-to-use update script located [here](https://github.com/gonzalo/gphoto2-updater) but you can just run the following command:

```shell
wget https://raw.githubusercontent.com/gonzalo/gphoto2-updater/master/gphoto2-updater.sh && chmod +x gphoto2-updater.sh && sudo ./gphoto2-updater.sh
```

---

### Under Construction Below

---

#### Astronomy Software

##### SExtractor

```shell
sudo aptitude install sextractor
```

##### SCAMP

In addition to fftw and atlas, SCAMP requires CDSclient and PLPlot:

```shell
sudo aptitude install fftw3 fftw3-dev

sudo aptitude install libatlas-base-dev libatlas-dev

wget http://cdsarc.u-strasbg.fr/ftp/pub/sw/cdsclient.tar.gz

tar -zxvf cdsclient.tar.gz

cd cdsclient-3.80/

./configure

make

sudo make install
```

Install PLPlot with aptitude:

```shell
sudo aptitude install libplplot-dev
```

Get the latest version of SCAMP from the astromatic web site:

```shell
wget http://www.astromatic.net/download/scamp/scamp-2.0.4.tar.gz

tar -zxvf scamp-2.0.4.tar.gz

cd scamp-2.0.4

./configure --with-atlas-libdir=/usr/lib/atlas-base --with-atlas-incdir=/usr/include/atlas --with-fftw-libdir=/usr/lib --with-fftw-incdir=/usr/include --with-plplot-libdir=/usr/lib --with-plplot-incdir=/usr/include/plplot

make

sudo make install
```

##### SWarp

```shell
sudo aptitude install swarp
```

#### Astrometry.net

```shell
sudo aptitude install astrometry.net
```

##### Astrometry.net indicies

There are several options for index files for the astrometry.net solver.  Based on a note on the web page indicating that they are better for wide field images, we choose the index files from:  http://broiler.astrometry.net/~dstn/4100/

To get them:

```shell
cd /usr/share/data

sudo wget -A fits -m -l 1 -nd http://broiler.astrometry.net/~dstn/4100/
```

This will get all fits files from the directory.

