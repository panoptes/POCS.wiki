This document will present an overview of how to get started coding within Project PANOPTES, from setup to `git commit`.

### Setup
The first thing to do is make sure you have a suitable environment for development.

#### Software Requirements
Have you bootstrapped your system? 

```shell
wget https://raw.githubusercontent.com/panoptes/Hardware/master/bootstrap.sh && bash bootstrap.sh
```

This will install all required software, download the repositories, and set up all the relevant environment variables that you need. In particular, it assumes you have something like the following:

```shell
export PANDIR=/var/panoptes/
export POCS=$PANDIR/POCS                                                                                                         
export PIAA=$PANDIR/PIAA                                                                                                          
export PACE=$PANDIR/PACE
```

We will refer to these as `$POCS`, `$PANDIR`, etc. below.

### Log Files
Log files are stored in `$POCS/logs/`.  To watch the main log file:

```shell
tail -f $POCS/logs/panoptes.log
```
_**TODO:** How to change running log levels_

### Interactive Shell
While doing development, it is often easiest to use the object interactively. [IPython](http://ipython.org/) is an interactive python shell that offers some nifty features.

```Shell
CD $POCS

ipython
```
From here you will be in a running shell. To get started:

```Python
>>> import panoptes.panoptes as panoptes
>>> pan = panoptes.Panoptes()
```

_**TODO:** Better description_