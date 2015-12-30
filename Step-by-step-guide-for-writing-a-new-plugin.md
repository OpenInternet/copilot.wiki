# IN PROCESS

I am creating a Bro plugin right now tto do byte-sequence based blocking.

## Installation script

* Copy the example [install file](https://github.com/OpenInternet/co-pilot/tree/master/docs/example_plugin) into your project folder.
* make it executable
* find an installation tutorial
https://www.bro.org/sphinx-git/install/install.html#installing-bro
* make a function to install Bro

* Make a function to configure bro.
The [quickstart tutorial](https://www.bro.org/sphinx-git/quickstart/index.html) states a few basic configuration changes that need to occur for Bro to run.

> n $PREFIX/etc/node.cfg, set the right interface to monitor.

Since CoPilot will repeadedly be turning on and off I am going to put this change in the startup script instead of the installation script.


> In $PREFIX/etc/networks.cfg, comment out the default settings and add the networks that Bro will consider local to the monitored environment.

> In $PREFIX/etc/broctl.cfg, change the MailTo email address to a desired recipient and the LogRotationInterval to a desired log archival frequency.




and configure bro

## Creating a Config Writer

* Copy the [example plugin config.py](https://github.com/OpenInternet/co-pilot/tree/master/docs/example_plugin) into your project folder 

## Creating a start script

The [quickstart tutorial](https://www.bro.org/sphinx-git/quickstart/index.html) states a few basic configuration changes that need to occur for Bro to run.

> n $PREFIX/etc/node.cfg, set the right interface to monitor.

I use a simple shell script to identify the current wireless name, and then set out node.cfg. 

### Identify the wireless interface
```
local wlan_name=$(awk "NR==3 {print \$1}" /proc/net/wireless |grep -E "^w.*$" |sed 's/://')

# If we can't find the wireless name in /proc/net/wireless we should fall back.
if [[ -z "${wlan_name-}" ]]; then
    wlan_name=$(find /sys/class/net/w* | xargs -I % find %/wireless |cut -d / -f 5)
fi

# If we still could not set it, then we should abort.
if [[ -z "${wlan_name-}" ]]; then
    echo_error "No wireless interface found. Exiting."
    exit 1
fi

```

### Set the node.cfg with the correct interface

```
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO 
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO
```


## Creating a supervisor configuration

## Creating your package configuration file

## testing your plugin