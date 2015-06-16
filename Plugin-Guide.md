
## What is a plugin

## What does a plugin consist of

An example plugin can be found in [the docs repository](https://github.com/OpenInternet/co-pilot/tree/master/docs/example_plugin).

### Required package files

* package.conf

The configuration file for the package.

* supervisor.conf

The supervisor program configuration that you want added to the final supervisor.conf

* config.py

The python file that contains the ```ConfigWriter``` object used to write and validate configs.

* install

The executable script that is used to install and configure the package.

* start

The executable script that is used to start and clean up after the package.

* \__init\__.py

An empty file that allows co-pilot to use this folder as a package.

## How do I write a plugin?

### Naming your plugin

### Adding the required files for your plugin

### Adding a package configuration file

### Creating an install script

### Creating a supervisor script

### Creating a start script

### Creating a config file

### Adding a watchdog rule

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
