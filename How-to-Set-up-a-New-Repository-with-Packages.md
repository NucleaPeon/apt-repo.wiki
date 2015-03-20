# Introduction

The `apt-repo` command can be run without any optional command line arguments. This will create a repository in your current directory with default settings. It's useful while experimenting or testing with the software. The default repository directory path is `./foo`.

To keep the tutorial brief, no additional command line arguments will be used. However, if you are setting up a public repository, it is recommended to use or customize the following arguments and supply them with **each** `apt-repo` command:

* `--directory`: `/var/www/`
* `--platforms`: `wheezy`, `testing`, `unstable`, `stable` 
* `--restrictions`: `main`, `non-free`
* `--architecture`: Defaults to your current arch, but recommended are: `all`, `source`, and your current arch. (You can find your current architecture by running `arch` on your command line)

**To reiterate: they must be supplied with every** `apt-repo` **command** to take effect.

# Tutorial

## Pre-Requisites

1. You must have a webserver installed. We recommend `apache2` as it is fairly standard across Apple, Microsoft, GNU and Unix -based platforms.

2. `apt-repo` is based on `python3`, this must be installed to run.

## Create the Repository

1. Create the package: 

    `apt-repo create`
2. Create an empty Package:

    `apt-pkg create mypackage`
3. Create the directory structure for our Package script:

    `mkdir -p ./usr/local/bin`
4. Create the script for the Package, save to `./usr/local/bin/helloworld`:

```
    #!/usr/bin/env python3
    print("Hello World")
```
5. Give our script run permissions:

    `chmod a+x ./usr/local/bin/helloworld`
6. Add script to our Package:

    `apt-pkg add mypackage usr`
7. Build the empty Package:

    `apt-pkg build mypackage`
8. Add the empty Package to the Repository:

    `apt-repo add mypackage_0.1_[arch].deb`

## Host the Repository



