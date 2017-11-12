## Overview

This procedure will do a comparison of the rotation axis of two separate images. For the first image the camera is held fixed while pointing its alignment toward the celestial pole (no RA or Dec movement) while allowing the celestial sphere to rotate. In the second image the Declination axis is fixed and the mount is rotated on the RA axis from east-to-west (and back). The center of rotation from the first image (in XY pixel coordinates) can be compared to the center of rotation from the second image, giving an altitude offset between the two images. Additionally, the shape of the arc that is generated from the stars will tell you about the azimuthal alignment. See below for details.

## Prerequisites

#### Mount movement
You should ensure that your mount is capable of taking itself from the Park position (RA axis horizontal, cameras pointing roughly down) to Home (RA axis vertical, cameras pointing roughly toward Polaris) and back to Park.

#### Plate-solving

This procedure also relies on the ability to plate-solve the polar image that is taken. You can test this ability by running the following test from the command line:

```bash
> cd $POCS
> pytest -xv pocs/tests/test_images.py
```

## Procedure

> :warning: Before a drift alignment test is performed make sure your mount can go roughly to the Home position (axis vertical, looking at Polaris) properly. The procedure below will move the mount from one extreme position to the other based off the center being roughly the Home position. The point of the procedure below is to do small refinements to this position.

> :warning: Also note that this procedure will ignore unsafe weather readings. It is assumed you are keeping a close eye on the unit during this entire procedure.

Given a PANOPTES unit running PAWS and POCS shells, do the following:

1. Open a page on PAWS (port 8888, e.g. http://localhost:8888 if logged into the NUC directly).
2. Setup the unit by running `setup_pocs` in the pocs_shell.
3. Type `web_listen` so that POCS listens for messages from PAWS, thus enabling PAWS to take actions. This will also make some action buttons appear at the bottom of PAWS:

![](https://github.com/panoptes/panoptes.github.io/blob/master/images/drift_align/paws-buttons.png)

4. Click the "Unpark" button, which should move the mount to the home position (i.e. facing towards Polaris).
5. Click the "Polar Align" button. 

This will run through one test, first taking pictures of polaris without moving the mount, generating a "star trails image rotating around Polaris. It will then move the RA axis to the eastern extreme with the camera still pointed toward Polaris and perform a nearly 180 degree slew, while exposing the cameras, until the camera box is positioned on the western extreme but with the box still pointing to the north. The mount will then go in the opposite direction doing the same task and finally return to home.

The images from the RA axis rotation will be overlayed with the image from the stationary "star trails" image. The offset between the two images will show the displacement in altiutde along with a red arrow that indicates the direction the altitude should be adjusted.

After adjustment the procedure can be immediately repeated by pressing the "Polar Align" button again.  When the entire procedure is complete, press the "Park" button to park the mount.  In `pocs_shell` type `Ctrl-c` to exit the `web_listen` command. (Note that cancelling will send the mount to park if the Park button wasn't pressed but pressing the button should be the default).




An example session (`ganymede` is the name of the machine running this unit):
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