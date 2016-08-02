# POCS Scheduling


# **NOTE: Scheduling is under review and all of the below might change**

## Scheduling Scheme

The basic function of the scheduler is to return an instance of a target object (described below) which is chosen as the most appropriate target to observe at the time.  As different science projects will want different scheduling schemes and even a single project may want to tweak its scheduling scheme based on actual performance we need a flexible, but simple method for implementing and changing the scheduler.

First I will describe a simple scheduler very similar to what is in use at the MLO prototype, then I will discuss a more general scheduler which I am calling a "weighted dispatch scheduler".  I propose we implement the weighted dispatch scheduler as the simple scheduler can be formed from the weighted dispatch scheduler using appropriate (and very simple) weight functions.

### Simple Scheduler

The simplest version of a scheduler is what we used on the prototype .  The simple scheduler will read a text file which is a list of targets with their properties (this is slightly different than the MLO prototype which used one file for each target).  The targets in the file are in priority order, so the scheduler will examine the targets one at a time (in order) and as soon as it finds one which is observable, it will return that as the chosen target.

### Weighted Dispatch Scheduler

A more general scheduler might read in a list of targets and perform a calculation to determine which is the most desirable target to observe at that time.  To do so, it would construct a merit value for each target which is a sum of many different merit terms.  The total merit value of an object would be the sum of all the merit terms, each multiplied by a weighting factor for that term, then the sum is multiplied by the target's overall priority.  This basic idea follows the general outline of the scheduler described in [Denny (2004)](http://adsabs.harvard.edu/abs/2004SASS...23...35D).

Each weighting term in the scheduler would also have veto power.  For example, we might want to prefer targets high in the sky where conditions are generally better.  To do so, we might form a merit function that was proportional to the elevation of the target.  If the target's elevation was below the horizon, the merit term would then veto the target.

Thus a merit function should return a tuple of values.  The first element is the numerical value of the merit.  The second is a boolean value of whether or not the target should be observed.

I suggest that we implement weighting terms in the scheduler as methods or functions.  The scheduler's `get_target` method would have a dictionary of terms to use and their relative weights (which we should probably populate based on a YAML config file).  The `get_target` method would then loop through the dictionary keys and call each method, multiply the numerical return by the weight in the weight dictionary, sum the results, and multiply by the target's overall priority.

I think we could implement the Simple Scheduler as a version of this weighted scheduler.  In this case, the only term would be a simple determination of whether the target was observable or not (possibly taking in to account whether the target will set before the visit is completed).  This merit term would just return 1 as the merit and populate the veto boolean value as appropriate.  If this was the only term, then it has the effect of vetoing any unavailable targets and simply choosing the highest priority target that is available.  This would decouple target priority from position in the text file, so we would have to assign each target a numerical priority, but it matches the behavior of the Simple Scheduler described above.

### Merit Terms

Here is a brief list of a few example merit terms we might implement:

* **observable**: Return 1 if the target is observable (i.e. above the horizon) or veto the target if not.
    * Some complexity could be folded in to this such as estimating how long the visit will take and checking that the target will not set or will not cross the meridian during the visit.
* **elevation**:  Return a weight based on how close the target is to its maximum possible altitude or veto if the target is not observable
    * This is a more complex form of the "observable" term above, but it has the effect of preferring targets near their presumed optimum observing conditions.  It would prefer to observe a target high in the sky over one just rising.
* **prefer_setting**: Return a weight based on how close the target is to its maximum possible altitude, but also add weight to targets which are setting (i.e. on the West side of the meridian for the northern hemisphere) or veto if the target is not observable
    * This is a more complex form of the "elevation" term above, but it prefers setting targets under the logic that they will disappear from the night sky over the following weeks and should thus be observed while they are available.
* **avoid_moon**:  Return a weight based on the desire to observe as far as possible from the moon.  Could be continuous as a function of moon separation or simply veto targets within a threshold distance of the moon.

There is also a general class of timing terms which may be useful for science projects which want to define cadences for observation.  For example, a timing term could veto a target if it has been observed recently to prevent targets from being repeated until a minimum duration has occurred.  Alternatively, a high weight could be applied to targets which have not been observed in a long time.  By adjusting the output of this term as a function of elapsed time since the last observation, a user could customize the cadence for their science.  This would require that we have a database of past observations, something we plan to include in `panoptes.image`.

## Target and Observation Objects

The target object should have several properties which define the observing process.  These can be broken up in to two groups: properties which describe the target object itself and properties which describe the observations to be taken.  Those descriptions of the observations to be taken will be contained in a list of observation objects (defined below).

### Target Object

* `target.name`: a string with the target's name
* `target.priority`: a float or int representing this target's priority relative to other targets (higher number = higher priority)
* `target.position`: an `astropy.coordinates.SkyCoord` object which defines the position of the target in RA and DEC
    * The epoch of the coordinates should be Jnow (stored in SkyCoord.obstime property)
    * The equinox of the coordinate should be J2000 (stored in SkyCoord.equinox property)
* `target.proper_motion`: (details to be defined) the rate of change of the RA and DEC
    * This value should be calculated for the time of observation
    * This will allow us to support non-sidereal tracking of objects in the future
* `target.visit`: a list of observation objects

Care needs to be taken in explicitly specifying epoch and equinox.  The wikipedia page about Equinox at `http://en.wikipedia.org/wiki/Equinox_(celestial_coordinates)` is useful and has this summary:  "Equinox is often confused with epoch with the difference between the two being that the equinox addresses changes in the coordinate system, while the epoch addresses changes in the position of the celestial body itself."

The observations to be taken of a given target define a "visit".  A visit is the minimum set of observations that can be scheduled for a target at one time.  Therefore, we will define a visit as a list of observation objects.


### Observation Object

An observation object contains information on the observations to be taken of a target.  One or more observations make up a visit which is what the system will complete before requesting a new target from the scheduler (unless interrupted).

The observations object must be able to describe several different possible configurations of Panoptes.  It must be able to handle a system with one or two cameras and it must be able to handle systems which use one shot color imagers (such as DSLRs) and monochrome cameras with filter wheels.

For a two camera system, we define one camera as the master and one as the slave.  The master camera is the one for which the image will be analyzed for pointing and tracking performance (if the panoptes.image tools as in use).  

In addition, the observation object should indicate whether the image should be analyzed before moving on to the next exposure.  One might want to do this so that the image can be astrometrically solved in order to check for and correct a pointing offset or as part of a tracking rate correction system.  One might want to skip these analysis in order to save the time for observations.  One strategy might be to take a short test exposure and analyze it before each set of long exposures which the system will not spend the time to analyze.

* `observation.master_exptime`: The exposure time (as an `astropy.units.Quantity` with time units) for the master camera
* `observation.master_nexp`: The number of exposures to take for the master camera at the above exposure time.  Defaults to 1.
* `observation.master_filter`: The filter to use for the observation.  Defaults to `None`.  For one shot color cameras such as DSLRs, this can be `None` or any value.
* `observation.analyze`: A boolean value (defaults to `False`) indicating whether the master images should be analyzed before moving on with subsequent observations.
* `observation.slave_exptime`: The exposure time (as an `astropy.units.Quantity` with time units) for the slave camera.  Defaults to `None`.
* `observation.slave_nexp`: The number of exposures to take for the slave camera at the above exposure time.  Defaults to `None`.
* `observation.slave_filter`: The filter to use for the observation.  Defaults to `None`.  For one shot color cameras such as DSLRs, this can be `None` or any value, but must match the filters defined in the `camera` object to be used.

A visit would then be a list of observation objects.

Note, that this system is designed only for a two camera system, but if we assume that all additional cameras are to be run identical to the slave, then we just apply the slave observation properties to all slave cameras and thus this would work for `n > 2` cameras under that assumption.

### Visit Examples

#### Visit Example for a Single DSLR

```
import astropy.units as u
import panoptes.scheduler.Observation
myobs = Observation(master_exptime=120*u.s,\
                    master_nexp=3)
myvisit = [myobs]
```

This observation would take three exposures of two minutes each with the one DSLR in the system (the various slave properties default to None).

#### Visit Example for Two DSLRs

```
import astropy.units as u
import panoptes.scheduler.Observation
myobs = Observation(master_exptime=120*u.s,\
                    master_nexp=3,\
                    slave_exptime=140*u.s,\
                    slave_nexp=3)
myvisit = [myobs]
```

In this example, the master and slave exposures are different.  We might do this for several reasons.  For example, if the master image is being analyzed, we can expose longer on the slave camera during the time used by the download and analysis process.  Having different exposure times means that the system will wait for both cameras to complete their observation before is moves on.

#### Visit Example for A Single CCD With Filter Wheel

```
import astropy.units as u
import panoptes.scheduler.Observation
Bobs = Observation(master_exptime=140*u.s,\
                   master_nexp=3,\
                   master_filter='B')
Vobs = Observation(master_exptime=130*u.s,\
                   master_nexp=3,\
                   master_filter='V')
Robs = Observation(master_exptime=120*u.s,\
                   master_nexp=3,\
                   master_filter='R')
myvisit = [Bobs, Vobs, Robs]
```
This will instruct the camera to take three 140 second exposures in the B filter, three 130 second images in the V filter, and three 120 second exposures in the R filter.

#### Visit Example for A CCD With Filter Wheel and a DSLR

```
import astropy.units as u
import panoptes.scheduler.Observation
Bobs = Observation(master_exptime=140*u.s,\
                   master_nexp=3,\
                   master_filter='B',\
                   slave_exptime=130*u.s,\
                   slave_nexp=3)
Vobs = Observation(master_exptime=130*u.s,\
                   master_nexp=3,\
                   master_filter='V',\
                   slave_exptime=130*u.s,\
                   slave_nexp=3)
Robs = Observation(master_exptime=120*u.s,\
                   master_nexp=3,\
                   master_filter='R',\
                   slave_exptime=130*u.s,\
                   slave_nexp=3)
myvisit = [Bobs, Vobs, Robs]
```

This will instruct the CCD camera to take three 140 second exposures in the B filter, three 130 second images in the V filter, and three 120 second exposures in the R filter.  While concurrently the DSLR will take three 130 second exposures during each of those observations.

#### Visit Example for a Single DSLR with a Test Image

```
import astropy.units as u
import panoptes.scheduler.Observation
mytestobs = Observation(master_exptime=10*u.s,\
                        master_nexp=1,\
                        analyze=True)
myobs = Observation(master_exptime=120*u.s,\
                    master_nexp=3)
myvisit = [mytestobs, myobs]
```

This observation would take three exposures of two minutes each with the one DSLR in the system after taking a single 10 second text exposure and analyzing it.

### Timeouts and Interrupts

An observation can be interrupted (by bad weather for example, so that the system can be parked for safety).  We also want to implement an observation time estimator method (`observation.estimate_duration()`) in the observation class and a similar estimator in the target class (`target.estimate_visit_duration()`, which would sum over all of the `observation.estimate_duration()` results in a visit).  The `observation.estimate_duration()` method would examine the properties of the observation and return an estimate (as an `astropy.units.Quantity` with time units) of how long the observation will take with overheads.

If the duration of an observation greatly exceeds the estimated time, then we should consider the observation failed and interrupt it.

## Target Database

We need a file which contains all of the potential targets for the scheduler to examine.  We could either keep the target list as a text file to be read or as an SQL database.  I'm inclined to start with a text file (probably in YAML) for simplicity and simplicity, though it may not scale as well to large numbers of targets.

The `scheduler` object will have a method called `get_target_list()` which reads the target database and returns a list of target objects for the scheduler to consider.

### Example YAML Database

```
- epoch: 2014.58
  equinox: J2000
  frame: icrs
  name: NGC 1333
  position: 03h29m01.992s +31d20m53.88s
  priority: 100
  proper_motion: 0.0 0.0
  visit: &id001
  - {analyze: false, master_exptime: 300, master_filter: null, master_nexp: 3, slave_exptime: 300,
    slave_filter: null, slave_nexp: 3}
  - {analyze: false, master_exptime: 120, master_filter: null, master_nexp: 5, slave_exptime: 120,
    slave_filter: null, slave_nexp: 5}
- epoch: 2014.58
  equinox: J2000
  frame: icrs
  name: IC 348
  position: 03h44m34.008s +32d09m47.88s
  priority: 80
  proper_motion: 0.0 0.0
  visit: *id001
```
