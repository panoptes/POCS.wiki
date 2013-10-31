# Panoptes Standard Coordinates #

## Sky Coordinates ##

Panoptes should always use J2000 coordinates when referring to sky coordinates.

We should use astropy.coordinates objects as the standard way of storing coordinates.  I could also be convinced that pyephem coordinates may be better, but I'm more familiar with astropy.coordinates and I prefer their API, so I will propose we use astropy.  I see several advanatges to using a coordinates object, rather than floats or strings:

1. Precession is built in, so we don't have to write our own precession method.
2. Formatting can easily be controlled.  We can output to decimal degrees, formatted hexagesimal strings, etc.
3. Conversion to other coordinate systems is available (i.e. galactic) should we later see a need for it.



## Coordinates Sent to a Mount ##

When the methods of the mount class communicate (via serial) with the mount hardware, we strongly encourage the author of the code for that particular mount type (i.e. Orion, Celestron, Meade, etc.) to **communicate with the mount using physical mount coordinates**:  Hour Angle (HA) and Declination.  There are several advantages to this:

1. Keeping all calculations relating to the conversion between J2000 (RA and Dec) to physical coordinates (HA and Dec) means that those calculations will always be consistent because we will know which corrections have been handled (i.e. precession to Jnow, refraction correction, etc.),
2. Issuing slew commands in physical coordinates relieves the author of the code for the individual mount type of having to insert checks for the internal mount time and location values.  This avoids potential confusion of the mount time and location are not matched to the time and location POCS.
3. Using physical cordinates means that the same serial slew command to the mount can also be used for parking.



## Coordinate Conversions ##

Because we will need to convert between J2000 coordinates and physical mount coordinates for all mounts, we should have a utility which does that conversion which all mounts use (rather than reproduce it for each mount).  We need a method, probably as part of the observatory class, which takes in J2000 coordinates and returns HA and Dec.

To begin with I think this should:

1. Convert from J2000 to Jnow
2. Convert Jnow to HA and Dec

We can later add things like atmospheric refraction correction, geocentric vs. topocentric coordinates, etc. as we see fit.




## Tracking Issues ##

Handling tracking properly requires some thought and planning.  First, let me state one obvious thing: we can not necessarily separate a slew command from a tracking command because if we wait until a slew is complete before then issuing a start tracking command, then the delay will allow the target to drift away before tracking starts.  We need to do a bit of background research to handle this properly for each mount.

Also, we need to confirm whether all of our mounts can handle non-sidereal tracking because we want to eventually have a model for tracking rate corrections.  We should probably have a boolean value as part of a standard mount object which states whether the mount can handle arbitrary tracking rates.

We need to check how the mounts expect the sequence of slewing and tracking commands, but I recommend that the slew_to_coordinates() method also start tracking as the default behavior.



## Pointing Model ##

We want to allow for later development of a pointing correction model.  This might be part of a utils package, but we need to account for it here.  I've not written one of these before, but I suggest that the pointing model method take the HA and Dec as input, then output a corrected HA and Dec.  In this case, it can be inseted in to the slew_to_coordinates() method of each mount, right before the command is sent to the mount hardware.

We may want to implement an empty model right away which simply takes HA and Dec in and returns the same values.  We can then have this in the mount methods as a placeholder.



## Tracking Model ##

In addition to pointing corrections, we also want to have tracking rate corrections.  Oli used this successfully in the MLO prototype, so he and I are going to look at implementing his version in python.  This method would simply return the correct RA and Dec rate given the current location (HA and Dec).  It would be called right before the slew_to_coordinates() method and would return the correct rates to use in that method.



## Other Issues ##

As Mike, Oli, and I discussed, we currently do not deal with periodic error.  I think we should proceed on the assumption that because of our coarse pixel scale, we do not need to deal with periodic error correction.  However, in case we later decide that it would be useful, I recommend we have a boolean attribute for each mount which indicates whether PEC is available for that mount (through our class).  This would be False for all mounts to begin with as we are not writing code to use it, but if we later implement it, we need to differentiate which mounts are capable of it.



## Mount Methods ##

* slew_to_coordinates()
    * inputs should be:
        * HA and Dec
        * RA tracking rate (in arcsec per second, use 15.0 in absence of tracking model).
        * Dec tracking rate (in arcsec per second, use 0.0 in absence of tracking model).
* slew_to_park()
    * no inputs, the park position should be defined in configuration
    * this may be just a wrapper around slew_to_coordinates() with the park position defined elsewhere
* connect()
    * Opens serial connection to mount.
* is_connected()
    * Sends test communication to mount to check communications.
    * Returns boolean value True if mount responds as expected, otehrwise returns False.
* is_slewing()
    * Querys mount to determine if it is slewing.
    * Returns boolean value.
    * For some mounts, this is a built in function.  For mount which do not have it we will have to write something based on how the coordinates are changing.
* check_coordinates()
    * Querys the mount for the current position of the mount.
    * This will be useful in comparing the position of the mount to the orientation indicated by the accelerometer or by an astrometric plate solve.
* sync_coordinates()
    * Takes as input, the actual coordinates (J2000) of the mount and syncs the mount on them.  Used after a plate solve.
    * Once we have a mount model, we would use sync only initially, then subsequent plate solves would be used as input to the model.



## Mount Attributes ##

* nonsidereal_tracking_available = True / False
* PEC_available = True / False