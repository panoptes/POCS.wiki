This document will present an overview of how to get started coding within Project PANOPTES, from setup to `git commit`.

## Bootstrap
Have you bootstrapped your system? 

```shell
wget https://raw.githubusercontent.com/panoptes/Hardware/master/bootstrap.sh && bash bootstrap.sh
```

This will install all required software, download the repositories, and set up all the relevant environment variables that you need. In particular, it assumes you have something like the following in your `.bashrc`:

```shell
export PANDIR=/var/panoptes/
export POCS=$PANDIR/POCS                                                                                                         
export PIAA=$PANDIR/PIAA                                                                                                          
export PACE=$PANDIR/PACE
```

We will refer to these as `$POCS`, `$PANDIR`, etc. below.

## Log Files
Log files are stored in `$POCS/logs/`.  To watch the main log file:

```shell
tail -f $POCS/logs/panoptes.log
```
_**TODO:** How to change running log levels_

## Tests
We ***cannot stress enough*** how important it is to write good tests. Plus it just makes it easier to develop.  We use [py.test] (http://pytest.org/latest/) (as per [astropy-affiliated-packages testing guidelines](http://astropy.readthedocs.org/en/latest/development/testguide.html))

py.test is simple to use. Tests should be place under any filename in a subfolder called `tests` within each submodule (e.g. `$POCS/panoptes/mount/tests`). Each file will be run by the testing suite (see below), but only the files and methods with `test_*` or `*_test` will run. See the [rules for test discovery](http://pytest.org/latest/goodpractises.html#conventions-for-python-test-discovery).

A simple example:

```python
# $POCS/panoptes/tests/test_simple_observatory.py

import pytest

from ..observatory import Observatory

def test_no_config():
    """ Creates an Observatory without a config file. We expect this to
    fail with an AssertionError because an Observatory requires a config.
     """
    with pytest.raises(AssertionError):
        obs_1 = Observatory()
```

```shell
$ cd $POCS
$ python setup.py test -t panoptes/tests/test_simple_observatory.py
running test
running build
running build_py
running build_scripts
============ test session starts ============

...<truncated>

============ 1 passed in 0.14 seconds ============
```

See the [testing guidelines](http://astropy.readthedocs.org/en/latest/development/testguide.html) for much more.

To run the entire test suite:

```shell
$ cd $POCS
$ python setup.py test --coverage
```

## Interactive Shell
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