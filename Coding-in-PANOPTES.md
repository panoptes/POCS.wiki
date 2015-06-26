This document will present an overview of how to get started coding within Project PANOPTES, from setup to `git commit`.

### Setup
The first thing to do is make sure you have a suitable environment for development.

#### Software Requirements
See [Setup Development Environment](https://github.com/panoptes/POCS/wiki/Panoptes-Computer-Setup#setup-development-environment)

### Getting the Project
```Shell
# Make a directory for Project PANOPTES
mkdir ~/panoptes && cd ~/panoptes/

# Clone the POCS repo
git clone https://github.com/panoptes/POCS.git

# Add a permanent variable to refer to project
echo 'export POCS=~/panoptes/POCS' >> ~/.bashrc && source ~/.bashrc

# Change to project directory
cd $POCS
```

We will refer to ```$POCS``` as the directory that contains the working files from github.

### Required Modules
Install the required Python modules for python:

```Shell
pip install -r $POCS/requirements.txt
```

### Log Files
You usually want to watch the log file from within the working directory itself:

```Shell
# Go to project directory
cd $POCS

# Follow the log file. It should have pretty colors.
tail -f panoptes.log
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


### Web Server

### 