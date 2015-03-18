This tutorial assumes you are running on a Debian distribution.


# Fastest Method
    # Creates a folder named "foo" when -d or --directory not specified in current directory
    apt-repo create 
    apt-repo add [ your .deb files here ]
    # grab the information for setting up a repository here and outputs in json format:
    apt-repo info 

## Method Gotchas:

1. architecture is assumed to be `arch` of the host machine. I have methods in place to convert certain arch strings like `x86_64` to `amd64`, but some architectures may slip through the cracks. 

2. Only one architecture is supplied, not source or any other architectures you want to support. Running `--architecture amd64 i386 source armhf` would provide multiple architectures

3. Defaults to `stable` as the platform. (Perhaps testing is a more sane default)

# Specific Method
    apt-repo create -d /var/www -f unstable testing
    apt-repo add [a list of debian packages] -d /var/www -f unstable testing
    apt-repo info -d /var/www -f unstable testing

## Method Gotchas

1. Like the Fastest Method gotchas, many settings are auto-determined unless specified.

2. Arguments must be specified in each command or the repository may not be detected (therefore accessible). I will implement a configuration file later that automatically sets these options without having to specify them for ecah command.

3. The number of options in each command can be large if repository is customized heavily.
    
# apt-repo info Example
(This example is based off my raspberry pi setup with no command line arguments supplied)
You will need the following line from the info output:

    {
       ...
        "webserverroot": "/home/pi/apt-repo/apt-repo/foo/debian"
       ...
    }

Take the webserverroot value and put it in your apache configuration. For this example, I modify the `/etc/apache2/sites-enabled/000-default` file and use the following configuration:

    <VirtualHost *:80>
        ServerAdmin webmaster@localhost
        DocumentRoot /home/pi/apt-repo/apt-repo/foo/debian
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

Note that `DocumentRoot` is the webserverroot line in the info action.

In order for apache2 to read the repository, you must change permissions of the repository directory.

    chown -R www-data:www-data /home/pi/apt-repo/apt-repo/foo/

You can also change permissions to `www-data:$USER` if you want filesystem access from your user to those files.
Remember to restart `apache2` for settings to take place.

# Publish to your Sources File

    apt-repo export > /etc/apt/sources.list/myrepo.list
    apt-get update