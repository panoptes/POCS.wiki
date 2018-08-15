## Overview

This procedure will do a comparison of the rotation axis of two separate images. For the first image the camera is held fixed while pointing its alignment toward the celestial pole (no RA or Dec movement) and image is taken that is then plate-solved to give us the position of Polaris. In the second image the Declination axis is fixed and the mount is rotated on the RA axis from east-to-west (and back). The center of rotation from the first image (in XY pixel coordinates) can be compared to the center of rotation from the second image (i.e. Polaris), giving an altitude offset between the two images. Additionally, the shape of the arc that is generated from the stars will tell you about the azimuthal alignment. See below for details.

#### Definitions

**POCS** (PANOPTES Observatory Control System): This is the main software that controls a PANOPTES unit. The default way of using POCS is via the `pocs_shell`, which is shown below.

**PAWS** (PANOPTES Administrative Web Site): A web page that runs on the PANOPTES unit that shows the status of the unit, including recent pictures. For the Polar Alignment you will be using PAWS for checking the images that are generated. (_Note: Using PAWS for checking the images is not required if for some reason you cannot get it working. The images are stored in a folder called `$PANDIR/images/align/<TIMESTAMP>/`.

## Prerequisites

#### Mount movement
You should ensure that your mount is capable of taking itself from the Park position (RA axis horizontal, cameras pointing roughly down) to Home (RA axis vertical, cameras pointing roughly toward Polaris) and back to Park.

The procedure below will move the mount from one extreme position to the other based off the center being roughly the Home position. The point of the procedure below is to do small refinements to this position.

#### Plate-solving

This procedure also relies on the ability to plate-solve the polar image that is taken. You can test this ability by running the following test from the command line:

```bash
cd $POCS

pytest -xv pocs/tests/test_images.py
```

#### PAWS

[PAWS](https://github.com/panoptes/PAWS) is a web server that runs on the NUC and shows the status of the running unit. For the Polar Alignment procedure we only use PAWS to view the final images that are produced. To start PAWS running before you begin the polar alignment:

```bash
cd $PAWS

python app.py
```

The $PAWS variable should already be set on your unit, but the default location is `/var/panoptes/PAWS`. It's not critical for the polar alignment to have $PAWS set, so it is okay to `cd /var/panoptes/PAWS` if you have used the default install locations.

## Procedure

> :warning: It is assumed you are keeping a close eye on the unit during this entire procedure. If at any time it looks like the mount or camera box might collide with the pier you should immediately turn off the mount power and resolve the issue.


Given a PANOPTES unit running PAWS and POCS shells, do the following:

1. Open a page on PAWS (port 8888, e.g. http://localhost:8888 if logged into the NUC directly). You will only use this to monitor the images being taken.
2. Setup the unit by running `setup_pocs` in the pocs_shell.
3. Type `unpark` to unpark the mount. You will get a warning if you forget this step. Note that the mount will not yet move.
4. Type `polar_alignment_test` to begin the testing procedure.

This will run through one test, which performs the following (see images below):

1. Take a 30 second image with the mount in the Home position and pointed toward the pole.
2. Move the mount until the RA axis horizontal and the cameras are still pointed toward pole.
3. Take a roughly 30 second image while moving the RA axis through the vertical position to the other side. 
4. Return to the Home position.

The image pointed at the pole will be plate-solved in order to determine the XY pixel coordinates of the celestial pole. 

The images from the RA axis rotation, which will feature a prominent star-arc*, will be overlayed with the image from the celestial pole. The XY pixel offset between the two images will show the displacement in altitude along with a red arrow that indicates the direction the altitude should be adjusted.

After adjustment the procedure can be immediately repeated by typing `polar_alignment_test` again.  When the entire procedure is complete, `park` the unit.  

_*Note: For units with really bright sky background, the software can sometimes have a hard time determining the shape of the arc. There is not currently a solution for this._

#### Example Images

Here is an example session from PAN006 where both the altitude and azimuth are slightly misaligned. The images below correct for altitude but not the azimuth, as can be seen by the horizontal distance between the red (where mount is pointing) and green (celestial pole) dots. The goal is to get the red dot to be as close as possible to the green dot.

Each image represents one iteration of the testing procedure.

<p align="center">
<a href="https://github.com/panoptes/panoptes.github.io/blob/master/images/drift_align/pan006-02.png" target="_blank">
<img src="https://github.com/panoptes/panoptes.github.io/blob/master/images/drift_align/pan006-02.png"></a>
</p>

> In this first image the mount is pointed too high and the red arrow indicates the altitude knob should be adjusted to lower the mount.

<p align="center">
<a href="https://github.com/panoptes/panoptes.github.io/blob/master/images/drift_align/pan006-03.png" target="_blank">
<img src="https://github.com/panoptes/panoptes.github.io/blob/master/images/drift_align/pan006-03.png"></a>
</p>

> After adjusting the altitude we have over-corrected and gone slightly too low.

<p align="center">
<a href="https://github.com/panoptes/panoptes.github.io/blob/master/images/drift_align/pan006-05.png" target="_blank">
<img src="https://github.com/panoptes/panoptes.github.io/blob/master/images/drift_align/pan006-05.png"></a>
</p>

> Getting closer

<p align="center">
<a href="https://github.com/panoptes/panoptes.github.io/blob/master/images/drift_align/pan006-06.png" target="_blank">
<img src="https://github.com/panoptes/panoptes.github.io/blob/master/images/drift_align/pan006-06.png"></a>
</p>

> If the altitude is close the red arrow will no longer display. Here we show an aligned altitude but note the displacement on the azimuth.


## Web Method

> :warning: The PAWS interface can be quirky at times and requires following the exact steps below. If at any step things become unresponsive (e.g. the buttons on PAWS), the whole thing has to be restarted.  If you have `ssh` access the above method via `pocs_shell` is preferred.

Given a PANOPTES unit running PAWS and POCS shells, do the following:

1. Open a page on PAWS (port 8888, e.g. http://localhost:8888 if logged into the NUC directly).
2. Setup the unit by running `setup_pocs` in the pocs_shell.
3. Type `web_listen` so that POCS listens for messages from PAWS, thus enabling PAWS to take actions. This will also make some action buttons appear at the bottom of PAWS:

![](https://github.com/panoptes/panoptes.github.io/blob/master/images/drift_align/paws-buttons.png)

4. Click the "Unpark" button, which should move the mount to the home position (i.e. facing towards Polaris).
5. Click the "Polar Align" button. 