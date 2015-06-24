
## What is a plugin

## What does a plugin consist of

An example plugin can be found in [the docs repository](https://github.com/OpenInternet/co-pilot/tree/master/docs/example_plugin).

### Required package files

* package.conf

The configuration file for the package. **REQUIRED**

* supervisor.conf

The supervisor program configuration that you want added to the final supervisor.conf

* config.py

The python file that contains the ```ConfigWriter``` object used to write and validate configs. **REQUIRED**

* install

The executable script that is used to install and configure the package.

* start

The executable script that is used to start and clean up after the package. **REQUIRED**

* \__init\__.py

An empty file that allows co-pilot to use this folder as a package. **REQUIRED**

## How do I write a plugin?

### Naming your plugin

A plugin must have a unique name. A plugin name should also be descriptive of its functionality so that trainers and other developers can identify the service to restart when profiles are behaving incorrectly.

### Adding the required files for your plugin

* Fork the [Co-Pilot repository.](https://github.com/OpenInternet/co-pilot)
* Add a folder in the [plugins directory](https://github.com/OpenInternet/co-pilot/tree/master/copilot/plugins) named similarly to the name of your plugin.
* Add the following blank files to this repository.
  * package.conf
  * supervisor.conf
  * config.py
  * install
  * start
  * \__init\__.py

### Creating a package config file

The ```package.conf``` file is a configuration file that Co-Pilot uses to load the package and properly integrate its functionality into the Co-Pilot user interface.

#### The info header

A configuration file must start with an *info header* that looks like the following:

```
[info]
```

#### Valid Values

**name:** The name of your plugin.

**config_file:** The name of the configuration file that Co-Pilot should write to.

**target:** The target(s) you would like trainers to be able to choose from.

**actions:**The action(s) you would like trainers to be able to choose from.

**directory:** The directory that co-pilot should store your config files in

#### Required Values

The following values are required.

* name
* config_file
* directory

#### Example Config

```
[info]
name = my_config
config_file = my_plugin.conf
target = "website"
actions = fake
          block
directory = /tmp/copilot/
```


### Creating an install script

### Creating a supervisor script

Co-Pilot uses [Supervisor](http://supervisord.org) to control starting, stopping, and restarting its plugins. If you create a file named ```supervisor.conf``` in your plugin directory Co-Pilot will append it to the existing supervisor.conf. This file should be a [valid supervisor program configuration section](http://supervisord.org/configuration.html#program-x-section-settings).

#### Example Supervisor Script

```
[program:myplugin]
command = /home/www/copilot/copilot/plugins/myplugin/start
directory = /home/www/copilot/copilot/plugins/myplugin
user = root
autostart=true
autorestart=true
```

### Creating a start script

**TODO**

### Creating a configuration file writer

**TODO**


### Adding a watchdog rule

Currently adding a watchdog rule is the only place where you will need to edit an existing piece of code. This will be streamlined in the future.

To edit this you will first need to open the [watchdog script](https://github.com/OpenInternet/co-pilot/blob/master/bin/watch_config).

You will then need to add your config file to the configs that it watches. You do this by adding the following line into the [main configuration block.](https://github.com/OpenInternet/co-pilot/blob/d200e33c896593314c751301faadd24e6015a8f0/bin/watch_config#L39-L45) 


```
config_handle.add_config("MYCONFFILE", "MYSUPERVISORNAME")
```

Replace ```MYSUPERVISORNAME``` with the name you gave your program in your ```supervisor.conf``` file. 

Replace ```MYCONFFILE``` with the ```config_file``` value from your configuration file.

## How do I install a plugin?

* Fork the co-pilot github repository
* Add your plugin to the [plugins folder.](https://github.com/OpenInternet/co-pilot/tree/master/copilot/plugins)

```
co-pilot/copilot/plugins/[PLUGIN_NAME]
``` 

* Follow the [Installation Guide](https://github.com/OpenInternet/co-pilot/wiki/Installing-Co-Pilot) replacing the URL of the core copilot repository with the URL of your repository.


## How do I troubleshoot my plugin?

### Restarting a plugin using the copilot user interface

In the copilot user interface, in the info menu you can restart a plugin by clicking on the circular arrow icon next to your plugins name.

![plugins page](https://raw.github.com/wiki/openinternet/co-pilot/images/plugins.png)

### Checking your plugins logs

Error log location.
```
/var/log/supervisor/PLUGIN_NAME-stderr---supervisor-*
```

Standard output log location.
```
/var/log/supervisor/PLUGIN_NAME-stdout---supervisor-*
```
