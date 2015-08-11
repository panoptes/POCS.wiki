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

## Bootstrap

There is a convenient script to bootstrap the system. Please use this. If this doesn't work, please amend the script or let us know. Thanks! 

Run the following in your terminal. The script will prompt you for your sudo password:

```shell
wget https://raw.githubusercontent.com/panoptes/Hardware/master/bootstrap.sh && bash bootstrap.sh
```