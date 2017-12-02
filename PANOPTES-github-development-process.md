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

## Set upstream repo

You'll be fetching changes made by other contributors from the upstream repo, `https://github.com/panoptes/POCS`, so tell git about that:

`git remote add --tags upstream https://github.com/panoptes/POCS.git`

# Start work on a feature

# Pickup changes from upstream
**Note: This only applies before you `git push` upstream.**




