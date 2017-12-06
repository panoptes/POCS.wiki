:warning: **Work in Progress** :warning: 

***


# POCS Setup on a Raspberry Pi

This is intended as a guide for installing software required for the camera box of a running PANOPTES unit. This page assumes you are using a Raspberry Pi 3 Model B with a [Sense Hat](https://www.raspberrypi.org/products/sense-hat/) installed.

The Pi is used both inside the computer box to control the unit as well as inside the camera box to control the cameras and get other environmental readings. To simplify things, the setup is the same for both.

There are a couple of pieces of software to get up and running in addition to that in the POCS repository.

## Getting Started

Before we begin installing software we want to set up our Pi with the correct directories and permissions.

### Setup User

For security reasons we want to have a user other than the built-in user for the Pi.

> NOTE: The rest of this page assumes you are using `panoptes` as the user name.

```
sudo adduser panoptes
# Answer the questions. Full name can be anything and the other
# fields can be blank. Choose an appropriate password

# Make the new user a power user
sudo adduser panoptes sudo

# Allow access to the USB devices
sudo adduser panoptes dialout
```

After creating the user, logout of the `pi` user and log in as the new user. We will then change a few configuration items in `Menu -> Preferences -> Raspberry Pi Configuration`. 

1. Make sure to change the default password for the `pi` user. (_Note that in future versions we will work to delete the `pi` user altogether, but this can be complicated_).
2. Change the Hostname to something descriptive, e.g. `cameraboxpi` or `computerboxpi` depending. 
3. Make sure the Boot option is set at "To Desktop" (this can be switched once setup is done to use less resources). 
4. Make sure the Auto Login option is checked for the current user. 

When done press OK and the system should ask you to reboot, which you should do.

After the reboot, login again as `panoptes`.

No proceed to follow steps 3 and 4 in this [guide on Pi security](http://kamilslab.com/2017/01/29/5-best-basic-security-tips-and-tricks-every-raspberry-pi-user-needs-to-take/) for extra security measures (not required but highly recommended).

### Setup folders and environment variables

Setup the folders that POCS is expecting to find along with the different environment variables used by the software to find these folders.

Add the following to your `$HOME/.profile`:

```
export PANDIR=/var/panoptes   # Main Dir
export PANLOG=${PANDIR}/logs  # Log files
export POCS=${PANDIR}/POCS    # Observatory Control
export PAWS=${PANDIR}/PAWS    # Web Interface
export PIAA=${PANDIR}/PIAA    # Image Analysis
export PANUSER=panoptes       # PANOPTES linux user
```

After saving the file, continue with the following steps:

```
# Use the new variables in this session
source $HOME/.profile

sudo chown -R 777 $PANDIR
sudo chown -R panoptes:panoptes $PANDIR
mkdir -p ${PANDIR}/logs
mkdir -p ${PANDIR}/images
mkdir -p ${PANDIR}/astrometry/data
mkdir -p ${PANDIR}/tmp
```

### Install dependencies

There are a few required dependencies to install but we first want to update the entire system. This will prompt you to confirm and may take a while to install depending on how out of date your system is:

```
sudo apt update && sudo apt full-upgrade
```

Once the above has finished, install the dependencies:

```
sudo apt install astrometry.net
```

We also want to configure astrometry.net to look for data in a certain location. We will download the data later on but you can add the directory now:

```
echo "add_path ${PANDIR}/astrometry/data" | sudo tee -a /etc/astrometry.cfg
```

### Download POCS

Grab the latest version of POCS:

```
wget https://github.com/panoptes/POCS/archive/develop.zip

# Move to our location
mv develop.zip $PANDIR
unzip develop.zip

# Rename the directory
mv POCS-develop POCS
```

> Note: We are not going to install POCS just yet but we will use some of the files in the directory in the steps below.

### Install Software

#### gphoto2
gphoto2 is used for low-level camera control. Fortunately the setup is simple thanks to the [`gphoto2-updater`](https://github.com/gonzalo/gphoto2-updater) script. Double-check the installation instructions on their site, but it should be as simple as:

```
wget https://raw.githubusercontent.com/gonzalo/gphoto2-updater/master/gphoto2-updater.sh && chmod +x gphoto2-updater.sh && sudo ./gphoto2-updater.sh
```

#### Anaconda and friends
[Anaconda](https://anaconda.org/) makes software setup easier. Specifically, it gets us python up and running in a simple fashion and let's us create a default environment for installing other software. 

The Raspberry Pi has an ARM processor so you can't use the regular version of conda. Luckily there is a setup specifically for the RPi called [Berryconda](https://github.com/jjhelmus/berryconda) that we can use that also provides a number of packages we will need. 

```
# Download latest
wget https://github.com/jjhelmus/berryconda/releases/download/v2.0.0/Berryconda3-2.0.0-Linux-armv7l.sh

# Make the file executable
chmod +x Berryconda3-2.0.0-Linux-armv7l.sh

# Run the file. Agree to the license when asked, choose default install directory,
# and say Yes to appending the PATH to your .bashrc file
./Berryconda3-2.0.0-Linux-armv7l.sh -b
```

After this has finished you need to make your Pi aware of anaconda by logging out of the terminal and opening a new one. After you have done this verify your Python version:

```
# Verify python - exact version might differ but should be 3.6+
python -V
Python 3.6.1
```

### Create Environment

In order to keep our POCS specific items isolated from anything the Pi itself might need, we create a separate environment for all of our PANOPTES items:

```
# Go back to home directory
cd

# Create environment
conda create -n panoptes-env python=3
```

The command requires at least one package be specified and since we are using miniconda and on a Pi we don't want to pull in a lot of packages we don't need. We use `scipy` because we know we will need it. The rest of the required options are installed next.

First, we want to activate the new environment and use it by default on the Pi

```
echo 'source activate panoptes-env' >> $HOME/.bashrc
source $HOME/.bashrc
```

After you have done this, you will see `panoptes-env` in your shell, which will appear something like: `(panoptes-env)panoptes@camerapi:/home/panoptes $` where the `/home/panoptes` changes according to your current directory.

### Install Conda packages

Conda install binary (pre-compiled) versions of packages, which on the Raspberry Pi can save a lot of time. There are a few of the larger Python modules that we want to install via conda. Conda also supports "channels", which are versions of these modules created by the community, that contain some of these packages. For the Raspberry Pi, the best supported is the [rpi channel](https://anaconda.org/rpi/repo), which has packages specifically for the Pi and is made by the same people as Berryconda. We can add the channel as follows. 

```
conda config --add channels rpi
```

Now we want to install some packages. Note that this might pull in some other packages as well so you will see a prompt asking you to confirm the install. Type `Y` to confirm when asked.

```
conda install -c rpi scipy numpy matplotlib scikit-image astropy pytest pyserial pyzmq jupyter_console
```

### Install Python Modules
The list of modules that POCS requires to run properly is in `$POCS/requirements.txt`. To install these modules we will use the `pip` command, which we first want to upgrade:

```
pip install --upgrade pip
pip install -r $POCS/requirements.txt
```

Note that you might get a failure on `pygraphviz` for this command. This module isn't strictly necessary and the error can safely be ignored.

This last command can take up to an hour to complete so is a good time to take a break.

### Install POCS

We have already downloaded the POCS folder and now that all dependencies are installed we want to install the POCS module itself:

```
cd $POCS
python setup.py install
```