# IN PROCESS

I am creating a Bro plugin right now tto do byte-sequence based blocking.

## Installation script

* Copy the example [install file](https://github.com/OpenInternet/co-pilot/tree/master/docs/example_plugin) into your project folder.
* make it executable
* find an installation tutorial
https://www.bro.org/sphinx-git/install/install.html#installing-bro
* make a function to install Bro

```sh
readonly BRO_DIR=/opt/bro

#Install the actual package
# https://www.bro.org/sphinx/install/install.html
install() {
    echo "installing package $PACKAGE_NAME"
    cd "$SETUP_DIR"
    git clone --recursive git://git.bro.org/bro
    cd bro
    # We don't want the development version
    # The 2.4 version works in testing.
    git checkout release/2.4
    git submodule update --recursive --init
    # We want to install bro in a known directory
    ./configure --prefix="$BRO_DIR"
    make
    make install
}

```

* Installing Bro-Plugins

It was after actually running this script that I realized that compiling & installing this on an embedded device takes AGES. But, that cannot really be helped.


Bro can use a series of its own plugins. One line caught my eye when installing bro.
> LibGeoIP is probably the most interesting and can be installed on most platforms by following the instructions for installing libGeoIP and the GeoIP database.

I have some fun ideas about extending bro in the future by adding blocking rules for all content hosted in one country or another based off of an ip address' GeoIP address. I won't be doing this in the current plugin. But, if I was interested I could follow the [geolocation installation instructions](https://www.bro.org/sphinx-git/frameworks/geoip.html#geolocation) with some code like the below.

```sh
readonly BRO_DB_DIR=/usr/share/GeoIP

# https://www.bro.org/sphinx/frameworks/geoip.html#geolocation
install_geoip() {


    # Download Source files
    cd "$SETUP_DIR"
    wget http://geolite.maxmind.com/download/geoip/database/GeoLiteCity.dat.gz
    gunzip GeoLiteCity.dat.gz

    mkdir -p "$BRO_DB_DIR"
    mv GeoLiteCity.dat "$BRO_DB_DIR"/GeoIPCity.dat
}



```

* Make a function to configure bro.
The [quickstart tutorial](https://www.bro.org/sphinx-git/quickstart/index.html) states a few basic configuration changes that need to occur for Bro to run.

> n $PREFIX/etc/node.cfg, set the right interface to monitor.

This defaults to eth0. Since we do not support wifi bridging at this time this will work fine. If we add wife-bridging we will need to change to be the interface that create-ap creates.

> In $PREFIX/etc/networks.cfg, comment out the default settings and add the networks that Bro will consider local to the monitored environment.

CoPilot uses create_ap to control its Wi-Fi network creation. Create_ap defaults to 192.168.12.0/24 for its local network so we have hard coded that here.

```sh
define_local_networks() {
    # Rewrite the local networks config file
    # 192.168.12.0/24 is the default create_ap local network space.
    echo '192.168.12.0/24      Private IP Space' > "$BRO_DIR/etc/networks.cfg"
}
```

> In $PREFIX/etc/broctl.cfg, change the MailTo email address to a desired recipient and the LogRotationInterval to a desired log archival frequency.

I don't want e-mails going to anyone so I disable that all here.

```sh
disable_mail() {
    # Disable all emails
    sed -i 's/^MailHostUpDown.*/MailHostUpDown = 0/' "$BRO_DIR/etc/broctl.cfg"
    sed -i 's/^MinDiskSpace.*/MinDiskSpace = 0/' "$BRO_DIR/etc/broctl.cfg"
    sed -i 's/^MailConnectionSummary.*/MailConnectionSummary = 0/' "$BRO_DIR/etc/broctl.cfg"
}
```


I want to make sure that logs are rotated quickly, and that logging expires quickly because of the low memory on these devices. 

```sh
reduce_logging() {
    # Logging
    sed -i 's/^LogRotationInterval.*/LogRotationInterval = 600/' "$BRO_DIR/etc/broctl.cfg"
    sed -i 's/^LogExpireInterval.*/LogExpireInterval = 1/' "$BRO_DIR/etc/broctl.cfg"

    # Stats logging
    sed -i 's/^StatsLogEnable.*/StatsLogEnable = 0/' "$BRO_DIR/etc/broctl.cfg"
    # In case we ever decide to enable stats logging I still want it to expire
    sed -i 's/^StatsLogExpireInterval.*/StatsLogExpireInterval = 1/' "$BRO_DIR/etc/broctl.cfg"
}
```


## Creating a Config Writer

* Copy the [example plugin config.py](https://github.com/OpenInternet/co-pilot/tree/master/docs/example_plugin) into your project folder 

## Creating a start script

The [quickstart tutorial](https://www.bro.org/sphinx-git/quickstart/index.html) states a few basic configuration changes that need to occur for Bro to run.

> n $PREFIX/etc/node.cfg, set the right interface to monitor.

I use a simple shell script to identify the current wireless name, and then set out node.cfg. 

### Identify the wireless interface

```sh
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

```sh
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO 
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO
```

### Add the local network to the bro config

> In $PREFIX/etc/networks.cfg, comment out the default settings and add the networks that Bro will consider local to the monitored environment.

```sh
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO 
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO
```



## Creating a supervisor configuration

## Creating your package configuration file

## testing your plugin