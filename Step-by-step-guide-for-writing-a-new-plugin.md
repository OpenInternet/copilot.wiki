# IN PROCESS

I am creating a Bro plugin right now tto do byte-sequence based blocking.

## Installation script

* Copy the example [install file](https://github.com/OpenInternet/co-pilot/tree/master/docs/example_plugin) into your project folder.
* make it executable
* find an installation tutorial
https://www.bro.org/sphinx-git/install/install.html#installing-bro
* make a function to install Bro

* Make a function to configure bro.
the [quickstart tutorial](https://www.bro.org/sphinx-git/quickstart/index.html) states a few basic configuration changes that need to occur for Bro to run.

> n $PREFIX/etc/node.cfg, set the right interface to monitor.

> In $PREFIX/etc/networks.cfg, comment out the default settings and add the networks that Bro will consider local to the monitored environment.

> In $PREFIX/etc/broctl.cfg, change the MailTo email address to a desired recipient and the LogRotationInterval to a desired log archival frequency.

and configure bro

## Creating a Config Writer

* Copy the [example plugin config.py](https://github.com/OpenInternet/co-pilot/tree/master/docs/example_plugin) into your project folder 

## Creating a start script

## Creating a supervisor configuration

## Creating your package configuration file

## testing your plugin