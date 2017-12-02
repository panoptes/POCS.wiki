POCS follows a [branching scheme](http://nvie.com/posts/a-successful-git-branching-model/) wherein bug fixes and development of new features takes place on the `develop` branch and where periodic releases are done to the `master` branch. This document describes the process of creating an official versioned release.

### Step One: Create release branch off `develop`

From the `develop` branch, create a new branch with a name that reflects the new version number. For a version `v0.5.1` release:

```
(panoptes-env) $ git checkout -b release-0.5.1 develop
```

### Step Two: Update metadata for release

#### Modify the actual version

Version information is kept in the `$POCS/pocs/version.py` file and follows a [semantic version](https://semver.org/) scheme. For the most part this means that there will be "patches" to each "minor" release. A "major" release usually signifies a change that is not backwards-compatible or is otherwise large in scope. The format is `MAJOR.MINOR.PATCH`. 

#### Update the Changelog

We want to keep the Changelog up to date with the release so major changes should be outlined in a user legible way according to this [format](http://keepachangelog.com/en/0.3.0/). There is an "Unrelease" section at the top of the file which should be kept up to date with any changes as they are merged into `develop`, so doing a release should be just a matter of filling out the version number and date. From the above [url](http://keepachangelog.com/en/0.3.0/):

> A good change log sticks to these principles:
> * It’s made for humans, not machines, so legibility is crucial.
> * Easy to link to any section (hence Markdown over plain text).
> * One sub-section per version.
> * List releases in reverse-chronological order (newest on top).
> * Write all dates in YYYY-MM-DD format. (Example: 2012-06-02 for June 2nd, 2012.) It’s international, sensible, and language-independent.
> * Explicitly mention whether the project follows Semantic Versioning.
> * Each version should:
>   * List its release date in the above format.
>   * Group changes to describe their impact on the project, as follows:
>     * `Added` for new features.
>     * `Changed` for changes in existing functionality.
>     * `Deprecated` for once-stable features removed in upcoming releases.
>     * `Removed` for deprecated features removed in this release.
>     * `Fixed` for any bug fixes.
>     * `Security` to invite users to upgrade in case of vulnerabilities.

### Step Three: Commit the file and create a pull request against `master`

Give the commit a simple commit message that indicates the new version name. There is no need to duplicate the changelog information in the commit message.

Create a pull request against `master` via github. The `master` branch is locked and requires review by someone else before it can be accepted. Request that the team `panoptes/pocs-developers` review the pull request and it will notify the team.

### Step Four: Merge the pull request

_Note: This step is done after the above three steps and may or may not be performed by the same individual. Whoever merges the pull request (this step) should also complete the steps below._

After the pull request has passed all tests and has been reviewed it should be merged via github via the "Create a merge commit" option (which is not the default!).