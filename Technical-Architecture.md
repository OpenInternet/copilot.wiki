

![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/censorship_flow_overview.png)

## Core Components

The Co-Pilot includes the following components.

### Configuration Interface

The co-pilot will have a password protected administrative interface that will allow a trainer to customize the type of censorship that they are running on the device.

The current user interface is being implemented using [flask](http://flask.pocoo.org/). This work is being done in the [main co-pilot respository](https://github.com/OpenInternet/co-pilot).

![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/ap.config.png)

Currently implemented user interface elements are:
* [main menu](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/admin.py#L12-L26)
* [login page](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/admin.py#L12-L26)
* [Initial configuration](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/config.py#L13-L28)
* [Admin configuration](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/config.py#L32-L52)
* [new profile](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L16-L41)
* [load profile](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L97-L103)
* [edit profile](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L44-L70)
* [profile applied](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L74-L88)

![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/trainer_config_interface.png)

### Censorship System

A censorship system need to be put in to simulate a variety of censorship types.

#### DNS Based Censorship

In the latest co-pilot prototype DNS based blocking is provided by  running [dnschef](https://thesprawl.org/projects/dnschef/) persistantly using a [init script](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/chef.conf) and then having it [check](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/chef.conf#L33-L36) for a [external configuration file](https://thesprawl.org/projects/dnschef/#external-definitions-file) when restarting. This allows co-pilot to [set a dns blocking profile and then restart dnschef to initialize it.](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/models.py#L160-L174)

![Image of censorship system](https://raw.github.com/wiki/openinternet/co-pilot/images/dnschef.png)

#### DPI System

The co-pilot needs to be able to conduct various levels of deep packet inspection in order to simulate a variety of hostile digital environments. This system would identify different types of traffic and route them to various censorship filters (chains) for manipulation.

#### Traffic Filter

The system need to read the traffic rules put in place by the trainer and use them to sort incoming user traffic.

#### Censorship Filters

The co-pilot needs a range of digital censorship capabilities to easily show the impact of censorship. There are a variety of types of censorship. They can be roughly split into the following categories.

* Traffic Censor
Blocking of traffic. This will "throw-away" (drop) all the traffic that is passed through it.
 
* Traffic Throttler
Slowing traffic. This will delay traffic by "dropping" some of the traffic to force the users device to assume that it is on a slower network than it actually is.

* Traffic Spoofer
Faking traffic responses. This will fake certain traffic responses. This will include providing [actual international block pages](https://github.com/citizenlab/blockpages). The types of traffic to be spoofed needs to be very carefully thought out during the needs assessment process. 

* Pass Through
No censorship at all. This will be used for all traffic not selected for some kind of censorship.

### Access Point

The co-pilot needs to be easy for many trainees to use. As such, we have decided that the co-pilot should put out a wireless access point for students to connect to.
 
## [Wireless Access Point Implementation](https://github.com/OpenInternet/co-pilot/issues/15)

The access point was initialized and made configurable through the use of the [create_ap](https://github.com/OpenInternet/create_ap) program. The access point is initially started using an [init script.](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/create_ap.init) When this init script runs it [looks for a configuration file](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/create_ap.init#L35-L39), if that file exists it will run the command from that file. Co-pilot [creates this configuration file](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/models.py#L104-L111) and restarts create_ap when it changes the ap settings.

### Configuration Interface

The current user interface is being implemented using [flask](http://flask.pocoo.org/). This work is being done in the [main co-pilot respository](https://github.com/OpenInternet/co-pilot).
