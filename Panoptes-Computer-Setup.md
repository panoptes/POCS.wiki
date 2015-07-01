# Overview
These are instructions for setting up the computer software for a PANOPTES baseline unit. Current implementation is on an Intel NUC although POCS should be hardware agnostic.

## NUC Setup

We need to do a couple of things on the NUC to get it set up.

* Update BIOS
* Enable reboot on power loss
* Enable network boot

## Base OS Install

We use [Ubuntu Desktop 15.04](http://www.ubuntu.com/desktop) for the OS. Perform a default installation.

When it asks to set up a user, you are free to provide any info you want for the computer name, but please make the following username:

**Username:** panoptes

*Login Automatically?*

### Initial Steps
The following steps are done in a terminal. For Ubuntu, go to the system menu and type `byobu`, which is terminal with fancy features.

The first thing to do after a base install is perform a system update, make sure `aptitude` and `openssh-server` is installed for remote access, and then reboot the system to make sure it is all working. We use aptitude for package management as it is a little easier than `apt-get`.

```shell
# Update packages
sudo apt-get update
sudo apt-get install aptitude

# Install OpenSSH
sudo aptitude install openssh-server
    
# Install some essentials for building modules
sudo aptitude install build-essential

# Install additional useful software
sudo aptitude install git htop mongodb

# Upgrade system
sudo aptitude full-upgrade

# Add Dialout Group
sudo adduser panoptes dialout

# Reboot for fun
sudo reboot
```

## Project Requirements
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

# Check your python version
python -V
```

#### Additional Software

##### gphoto2
gphoto2 is lagging way behind in the repos for Ubuntu. Fortunately, there is an easy-to-use update script located [here](https://github.com/gonzalo/gphoto2-updater) but you can just run the following command:

```shell
wget https://raw.githubusercontent.com/gonzalo/gphoto2-updater/master/gphoto2-updater.sh && chmod +x gphoto2-updater.sh && sudo ./gphoto2-updater.sh
```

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

##### PLPlot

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

##### Astrometry.net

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

## Bootstrap File

You should be able to run the code below to automatically install everything above.

```Shell
#!/usr/bin/env bash

echo "************** Updating System and Installing Requirements **************"

# Update packages
sudo apt-get update
sudo apt-get install -y aptitude

# Install additional useful software
echo "Installing some required software"
sudo aptitude install -y openssh-server build-essential git htop mongodb fftw3 fftw3-dev libatlas-base-dev libatlas-dev sextractor libplplot-dev

# Add Dialout Group
echo "Adding panoptes user to dialout group"
sudo adduser panoptes dialout

# This is ~300 MB so may take a while to download
echo "Getting Anaconda"
wget https://3230d63b5fc54e62148e-c95ac804525aac4b6dba79b00b39d1d3.ssl.cf1.rackcdn.com/Anaconda3-2.2.0-Linux-x86_64.sh

# After download, install with following command, choosing default options except the very
# last option, and say 'yes' to whether you want to append to your .bashrc
echo "Downloading conda"
bash Anaconda3-2.2.0-Linux-x86_64.sh

# Update the anaconda distribution
echo "Updating conda"
conda update conda

# Check your python version
echo "Checking python version"
python -V

echo "Updating gphoto2"
wget https://raw.githubusercontent.com/gonzalo/gphoto2-updater/master/gphoto2-updater.sh && chmod +x gphoto2-updater.sh && sudo ./gphoto2-updater.sh

# Get and install cdsclient
echo "Installing cdsclient"
wget http://cdsarc.u-strasbg.fr/ftp/pub/sw/cdsclient.tar.gz
tar -zxvf cdsclient.tar.gz && cd cdsclient-3.80/ && ./configure && make && sudo make install && cd $HOME

echo "Installing SCAMP"
wget http://www.astromatic.net/download/scamp/scamp-2.0.4.tar.gz
tar -zxvf scamp-2.0.4.tar.gz && cd scamp-2.0.4
./configure --with-atlas-libdir=/usr/lib/atlas-base --with-atlas-incdir=/usr/include/atlas --with-fftw-libdir=/usr/lib --with-fftw-incdir=/usr/include --with-plplot-libdir=/usr/lib --with-plplot-incdir=/usr/include/plplot
make && sudo make install

echo "Installing SWARP and astrometry.net"
sudo aptitude install -y install swarp astrometry.net

echo "Getting astrometry.net indicies"
cd /usr/share/data && sudo wget -A fits -m -l 1 -nd http://broiler.astrometry.net/~dstn/4100/


echo "************** Done with Requirements **************"
echo "************** Starting with Project Install **************"

# Make a directory for Project PANOPTES
echo "Creating project directories"
sudo mkdir -p /var/panoptes/data/				# Metadata (MongoDB)
sudo mkdir -p /var/panoptes/images/webcams/		# Images
sudo chown -R panoptes:panoptes /var/panoptes/
echo 'Adding environmental variable: PANDIR=/var/panoptes/'
echo 'export PANDIR=/var/panoptes/' >> ~/.bashrc
source ~/.bashrc

# Clone repos
echo "Grabbing POCS repo"
cd /var/panoptes && git clone https://github.com/panoptes/POCS.git
echo "Grabbing PACE repo"
cd /var/panoptes && git clone https://github.com/panoptes/PACE.git
echo "Grabbing PIAA repo"
cd /var/panoptes && git clone https://github.com/panoptes/PIAA.git

# Add a permanent variable to refer to project
echo 'Adding environmental variable: POCS=$PANDIR/POCS'
echo 'Adding environmental variable: PACE=$PANDIR/PACE'
echo 'Adding environmental variable: PIAA=$PANDIR/PIAA'
echo 'export POCS=$PANDIR/POCS' >> ~/.bashrc
echo 'export PACE=$PANDIR/PACE' >> ~/.bashrc
echo 'export PIAA=$PANDIR/PIAA' >> ~/.bashrc
source ~/.bashrc

echo "Installing required python modules"
pip install -r $POCS/requirements.txt

# Upgrade system
echo "Upgrading system"
sudo aptitude -y full-upgrade

# Reboot for fun
echo "Rebooting system"
sudo reboot
```