# Introduction

The `apt-repo` command can be run without any optional command line arguments. This will create a repository in your current directory with default settings. It's useful while experimenting or testing with the software. The default repository directory path is `./foo`.

To keep the tutorial brief, no additional command line arguments will be used. However, if you are setting up a public repository, it is recommended to use or customize the following arguments and supply them with **each** `apt-repo` command:

* `--directory`: `/var/www/`
* `--platforms`: `wheezy`, `testing`, `unstable`, `stable` 
* `--restrictions`: `main`, `non-free`
* `--architecture`: Defaults to your current arch, but recommended are: `all`, `source`, and your current arch. (You can find your current architecture by running `arch` on your command line)

# Tutorial

## Pre-Requisites

1. You must have a webserver installed. We recommend `apache2` as it is fairly standard across Apple, Microsoft, GNU and Unix -based platforms.

2. `apt-repo` is based on `python3`, this must be installed to run and for this article, a minimum version of `0.9` is required.

## Create the Repository

1. Create the package: 

    `apt-repo create -d /var/www`
2. Create an empty Package:

    `apt-pkg mypackage create`
3. Create the Package script:

    ```
    #!/usr/bin/env python3
    print("Hello World")
    ```
    (Save to `helloworld` (no extension) and make it executable: `chmod +x helloworld`)
    
4. Add the script to the package file database:

    `apt-pkg mypackage add helloworld usr/local/bin`

5. Build the empty Package:

    `apt-pkg mypackage build`
6. Add the empty Package to the Repository:

    `apt-repo add mypackage_0.1_[arch].deb -d /var/www`

## Host the Repository

1. Get repository information:

   `apt-repo info -d /var/www`
2. Find the `webserverroot` line:

    ```
    {
        ...
        "webserverroot": "/var/www/debian"
    }
    ```
    `/home/$USER/foo` will be whatever your `--directory` or `-d` argument specifies.

3. Change your `apache2` `DocumentRoot`:

   ```
   <VirtualHost *:80>
	ServerAdmin webmaster@localhost

	DocumentRoot /var/www/debian
	<Directory />
		Options Indexes FollowSymLinks MultiViews
		AllowOverride None
		Order allow,deny
		allow from all
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log

	# Possible values include: debug, info, notice, warn, error, crit,
	# alert, emerg.
	LogLevel warn

	CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>
    ```
    
    **Apache pefers to host files in `/var/www`.**

4. Make sure `apache2` can read the directory and restart the service:

    `chown -R $USER:www-data /var/www && chmod -R 755 /var/www`

    `apache2ctl restart` or `/etc/init.d/apache2 restart`
5. Enable the repository in your sources lists:

    `apt-repo export -d /var/www > /etc/apt/sources.list.d/mypackage.list`
6. Update your repositories:

    `apt-get update`
7. Install your package:

    `apt-get install mypackage`
    It will say that the package cannot be authenticated. You will have to agree (Write `y` and press enter).
8. Run your script:

    ```
    $ helloworld
    Hello World
    ```

You have just set up your own Debian repository!