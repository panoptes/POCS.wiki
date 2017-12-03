This is a **WORK IN PROGRESS**.

The basic approach is referred to as a triangular workflow, with 3 git repositories ("repos"):
* upstream: This is `https://github.com/panoptes/POCS`
* origin: This is your clone (fork) of the upstream repo, typically `https://github.com/yourname/POCS`
* local: This is a clone of your origin repo, residing on your computer, where you will actually do development work.

It is called triangular because changes flow in one direction around the triangle:

* upstream -> local: Get changes from other folks into your local repo.
* local -> origin: Push your changes into your fork of upstream.
* origin -> upstream: Create a Push Request (PR) to ask for review of your changes.


# One time setup

## Create origin repo

1. Create an account on github if you don't already have one and log in as that user.
1. Navigate to `https://github.com/panoptes/POCS`
1. Click the fork button in the upper right of the page.

## Create local repo

_We assume here that you're using the git command line, and Unix like commands._

Pick a location where you'll create the directory with your copy of the POCS repo. For example, if you're working with multiple repos, you might use a naming scheme like:

`$HOME/git/github.com/`_upstream-user_`/`_upstream-repo-name_

If so, you'd create directory `$HOME/git/github.com/panoptes` and `cd` to that directory.
Next clone the POCS repo:

`git clone https://github.com/yourname/POCS.git   #` **Change yourname to your github user name.** 

This will create directory POCS in the current directory, download the git repo into POCS/.git, and unpack the HEAD commit of the primary branch into directory POCS.

**TODO: Add note about the need to setup the push URL, and pointers to github docs.**

## Set upstream repo

You'll be fetching changes made by other contributors from the upstream repo, `https://github.com/panoptes/POCS`, so tell git about that:

`git remote add --tags upstream https://github.com/panoptes/POCS.git`

# Start work on a feature

By feature we mean a new capability, test, bug fix, or documentation update. Ideally the feature is kept as small as possible (i.e. one feature, not a couple of features that were convenient to develop together); it may be code that is tested but otherwise dormant because there are not yet any callers, as changing the callers is another feature.

## Create feature development branch

For each feature, you'll want to start with the latest commit (change) on the the develop branch in the upstream repo, so make sure you have that in your repo:

`git fetch upstream`

Next create a branch for working on this feature... and only this feature... based on the latest commit on the upstream repo's develop.

`git checkout -b name-of-feature-branch upstream/develop`

## Develop your change

Edit whatever files you need to in POCS, and run tests (`cd $POCS; python setup.py test`). Whenever you have code that you want to save, commit it to your local repository:
* `# Get a list of the files that have been changed`
* `git status`
* `# Make sure the files are the ones you expect`
* `# Tell git which of those files you want to commit:`
* `git add dir-to-commit file1/to/commit file2/to/commit`
* `# Commit those changes`
* `git commit`

This last command will bring up an editor into which you need to add a comment describing your change. If you're just committing a small portion of your overall change, it is common to make it a very brief comment about your WIP (work in progress). For example: "wip - Test is working"


# Pickup changes from upstream
**Note: This only applies before you `git push` upstream.**
While you're developing your change, other changes may be merged into upstream/develop. When it is convenient (e.g. 

Once your feature is tested, you'll need to incorporate 

ready for review, you'll want to incorporate any changes that 



