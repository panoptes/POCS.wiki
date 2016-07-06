This document will present an overview of how to get started coding within Project PANOPTES, from setup to `git commit`.

## OS

PANOPTES units are running Ubuntu 16.04. Most development could probably be done on any OS assuming Python and required modules are properly installed (see below). Plugging in devices for development is probably best done with a linux machine.

## Python

We recommend a newer python (3.5) separate from whatever system python is already installed. The simplest way to do this is with the [Anaconda Installer](https://www.continuum.io/downloads).

## Python Libraries

Install the required libraries via the `requirements.txt` file:

```shell
> cd $POCS
> pip install -r requirements.txt
```

## Additional Software

_**TODO:** Install instructions_

* git
* mongodb
* astrometry.net (for plate solving)
* dcraw (for fits)
* cjpeg-tools (for pretty)

## Repositories

[POCS](http://github.com/panoptes/POCS) (Observatory Control Software) and [PAWS](http://github.com/panoptes/PAWS) (Administrative Web Site) will be the primary repositories.

## Environment Variables

The following variables (with defaults shown) are expected to be defined in the environment (e.g. `$HOME/.bashrc`):

```shell
PANUSER=panoptes
PANDIR=/var/panoptes  # Main Dir
PANLOG=$PANDIR/logs  # Log files
POCS=$PANDIR/POCS  # Main Observatory Control
PAWS=$PANDIR/PAWS  # Web Interface                                                                                                          
```

We will refer to these as `$POCS`, `$PANDIR`, etc. below.

## Log Files
Log files are stored in `$PANDIR/logs/`.  To watch the main log file:

```shell
tail -f $PANDIR/logs/panoptes.log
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
While doing development, it is often easiest to use the object interactively. [Jupyter](http://jupyter.org/) is an interactive python shell that offers some nifty features.

```Shell
cd $POCS

jupyter-console
```
From here you will be in a running shell. To get started:

```Python
>>> from pocs.core import POCS
>>> pocs = POCS(simulator=['weather', 'mount', 'cameras']) # or 'all'
```

See the examples in `examples/notebooks` for more details on how to use the software interactively.