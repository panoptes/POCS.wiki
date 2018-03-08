# Introduction

The standard POCS installation instructions assume you be using the standard PANOPTES hardware, i.e. DSLR cameras controlled via the `gphoto2` library. POCS does include support for a range of other hardware, however some require the installation of additional drivers. This page provides instructions on how to do this.

# Cameras

## SBIG/Diffraction Limited

POCS includes support for SBIG cameras from [Diffraction Limited](http://diffractionlimited.com/).

### Linux (including Raspberry Pi)

1. Download the Linux Dev Kit. At the time of writing this is only available via the [SBIG ftp site](ftp://ftp.sbig.com/), at ftp://ftp.sbig.com/pub/devsw/LinuxDevKit.tar.gz
1. Unpack the compressed archive to a convenient location, e.g. `tar -xvzf ~/Downloads/LinuxDevKit.tar.gz ~/Build/`
1. Find the driver library for your system. These are distributed as compiled shared/dynamically linked library files (`.so`). 
    * For x86_64 use `LinuxDevKit/x86/c/lib64/libsbigudrv.so`
    * For 32 bit x86 use `LinuxDevKit/x86/c/lib32/libsbigudrv.so`
    * For 32 bit ARM (e.g. **Raspberry Pi**) use `LinuxDevKit/arm/c/lib/libsbigudrv.so`
1. Either copy the appropriate `libsbigudrv.so` file to `/usr/local/lib/` or make a symbolic link, e.g. `sudo ln -s LinuxDevKit/arm/c/lib32/libsbigudrv.so /usr/local/lib/`).
1. Either copy or link the `LinuxDevKit/udev/51-sbig-debian.rules` file to `/etc/udev/rules.d`, e.g. `sudo ln -s LinuxDevKit/udev/51-sbig-debian.rules /etc/udev/rules.d/`


### Mac OS X

## Finger Lake Instruments

### Linux

### Mac OS X


