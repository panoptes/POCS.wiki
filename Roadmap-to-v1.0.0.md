Moving POCS toward a `v1.0.0` will involve a number of changes to the codebase and how it is managed. This document will outline the desired changes and their effect on development and also offer a projected timeline for those changes.

Overview of changes:

* Consolidation of POCS, PEAS, and PACE repositories
* Cleanup of meta items: `setup.py`, version numbers, `PanBase` and import, etc.
* Creation of releases and packages corresponding to version bumps
* Simplified install of POCS and system
* Make two explicit testing regimes, one for testing the software via unit tests and the other for testing and validating attached hardware
* Enforcement of ~~80~~ 100 char line length for pep8 conformance

Additionally there are a number of Issues to be developed/resolved that we want to occur in the `v1.x.x` stream. These are identified as part of the [v1.0 Milestone](https://github.com/panoptes/POCS/milestone/2).

To make this happen a number of steps will be taken:

1. ~~Consolidate POCS, PACE, and PEAS into temporary branch `v1.0-beta.0` in POCS.~~ [**complete**]
2. Fix major outstanding bugs in `develop` then merge into `master`. Create a `v0.x.x` release based off `master`. [~~Nov 2017~~ **complete 17.12.02**]
3. ~~Move PAN001, PAN006, and AstroHuntsman/POCS to `master` branch. [Nov 2017]~~
4. ~~Continue to do hotfixes for `v0.x.x` as required ~~to support PAN001, PAN006, and Huntsman until such time they are able to move to `v1.x.x`.~~ [Nov-Dec 2017]
5. ~~Continue feature development off `v1.0-beta.0`~~ [Nov-Dec 2017]
6. ~~Merge `v1.0-beta.0` into `develop`.~~ [Nov-Dec 2017]
7. Merge `develop` into `master` and generate a `v1.0.0` release. [Jan 2018] 
8. Continue normal development on `develop` branch with regular merge/release into `master` for each version bump.

> Note that we will be following a [semantic versioning](http://semver.org/) scheme and that every version bump will generate a release (step 8 above).

Going forward both the `develop` and `master` branches will be protected with merges only allowed after proper testing and review. Development should follow a proper cycle wherein an Issue (bug or feature) is identified, a branch is created off a local fork, and a PR is submitted against `develop`. Branches should be kept small and not contain items that are not identified in the Issue. Merges should default to squashing the commits unless given a valid reason to do otherwise. PRs should always include tests and appropriate docstrings and should maintain code coverage.
