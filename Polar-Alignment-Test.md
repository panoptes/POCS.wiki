# Polar Alignment Background
Written by James Synge based on description by Wilfred Gee

## Overview

A comparison of the rotation axis of two images was also performed. For the first image the camera is held fixed while pointing its alignment toward the celestial pole while allowing the celestial sphere to rotate, whereas in the second image the declination axis is fixed and the mount is rotated on the RA axis. The center of rotation from the first image can be compared to the center of rotation from the second image, giving an altitude offset between the two images. Similarly, the shape of the arc that is generated from the stars will tell you about the azimuthal alignment. See below for details

## Procedure

> :exclamation: Before a drift alignment test is performed make sure your mount can go to the Home position (axis vertical, looking at Polaris) properly. The procedure below will move the mount from one extreme position to the other based off the center being the Home position.

Given a PANOPTES unit running PAWS and POCS shells, do the following:

1. Open a page on PAWS (port 8888, e.g. http://localhost:8888 if logged into the NUC directly).
2. Setup the unit by running `setup_pocs` in 
2. In the pocs_shell, type web_listen so that POCS listens for messages from PAWS, thus enabling PAWS to take actions. This will also make some action buttons appear at the bottom of PAWS:
3. Click the "Unpark" button, which should move the mount to the home position (i.e. facing towards Polaris).
4. Click the "Polar Align" button

An example session:
```bash
➜  POCS git:(develop) ✗ bin/pocs_shell
Welcome to POCS Shell! Type ? for help
POCS > setup_pocs --simulator=all
2017-11-03 09:25:04 ganymede panoptes[24383] INFO ******************************** Starting POCS *********************************
2017-11-03 09:25:04 ganymede panoptes[24383] INFO Initializing PANOPTES unit
2017-11-03 09:25:05 ganymede panoptes[24383] INFO Loading state table: simple_state_table
2017-11-03 09:25:05 ganymede panoptes[24383] INFO Initializing observatory
2017-11-03 09:25:05 ganymede panoptes[24383] INFO       Setting up location
2017-11-03 09:25:05 ganymede panoptes[24383] INFO       Setting up mount
2017-11-03 09:25:05 ganymede panoptes[24383] INFO               Using simulator mount
2017-11-03 09:25:05 ganymede panoptes[24383] INFO       Setting up cameras
2017-11-03 09:25:05 ganymede panoptes[24383] INFO                        Simulated Focuser (SF8775) on /dev/ttyFAKE initialised
2017-11-03 09:25:05 ganymede panoptes[24383] INFO                        Simulated Focuser (SF8259) on /dev/ttyFAKE initialised
2017-11-03 09:25:05 ganymede panoptes[24383] INFO       Setting up scheduler
2017-11-03 09:25:05 ganymede panoptes[24383] INFO        Observatory initialized
2017-11-03 09:25:06 ganymede panoptes[24383] INFO Welcome Generic PANOPTES Unit!
2017-11-03 09:25:06 ganymede root[24383] INFO PANCHAT Hi there!
2017-11-03 09:25:06 ganymede root[24383] INFO PANCHAT Initializing the system! Woohoo!
POCS > web_listen
Starting messaging
Command publisher started on port 6500
Command subscriber started on port 6501
Message subscriber started on port 6511
Message publisher started on port 6510
2017-11-03 09:25:17 ganymede root[24383] INFO PANCHAT Now listening for commands from PAWS

```