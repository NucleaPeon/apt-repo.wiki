# Introduction

This software provides two runnable scripts for functionality:

* apt-repo
* apt-pkg

**apt-repo** is used for creating and updating your debian repository with. It can manage packages, create or delete a repository, search for packages and more. There are two pieces of documentation you can access with just the script.

    apt-repo --help
    apt-repo help

The first option provides the command line arguments with a list of optional command line arguments and their descriptions. The second option is an "action" which prints out a list of each performable action in the script itself and its relevant command line options.

The following are acceptable actions to perform with apt-repo:

* create
* delete
* modify
* gpg (in progress)
* info
* add
* export
* valid
* remove
* haspkg
* help


**apt-pkg** TODO This will contain package building utilities