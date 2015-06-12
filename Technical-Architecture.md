**Table of Contents**

* [Configuration Interface](https://github.com/OpenInternet/co-pilot/wiki/Technical-Architecture#configuration-interface)
* [Plugins](https://github.com/OpenInternet/co-pilot/wiki/Technical-Architecture#plugins)

*** DNS Blocking
#+BEGIN_QUOTE
![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/censorship_flow_overview.png)



## Configuration Interface

The co-pilot will have a administrative interface that will allow a trainer to customize the type of censorship that they are running on the device. The user interface is implemented using [flask](http://flask.pocoo.org/). This lightweight framework allows us to quickly modify the front end and add back-end functionality.  You can look at the [current set of user-interface elements](https://github.com/OpenInternet/co-pilot/wiki/User-Interface-Elements) for an example of the GUI structure and style.

![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/trainer_config_interface.png)

## Plugins

#### DNS

> "The most important feature would be for the tool to be able to block access to websites that trainees use a lot like Gmail, Yahoo, Facebook and Twitter during the training." - Initial Survey


> "I'd love it if there was a DNS redirection feature. This is something so fundamental to the Internet that we don't normally pay attention to it." - Initial Survey


In the latest co-pilot prototype DNS based blocking is provided by  running [dnschef](https://thesprawl.org/projects/dnschef/) persistantly using a [init script](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/chef.conf) and then having it [check](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/chef.conf#L33-L36) for a [external configuration file](https://thesprawl.org/projects/dnschef/#external-definitions-file) when restarting. This allows co-pilot to [set a dns blocking profile and then restart dnschef to initialize it.](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/models.py#L160-L174)

![Image of censorship system](https://raw.github.com/wiki/openinternet/co-pilot/images/dnschef.png)

### Access Point Creation

The co-pilot needs to be easy for many trainees to use. As such, we have decided that the co-pilot should put out a wireless access point for students to connect to. The access point was initialized and made configurable through the use of the [create_ap](https://github.com/OpenInternet/create_ap) program. The access point is initially started using an [init script.](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/create_ap.init) When this init script runs it [looks for a configuration file](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/create_ap.init#L35-L39), if that file exists it will run the command from that file. Co-pilot [creates this configuration file](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/models.py#L104-L111) and restarts create_ap when it changes the ap settings.

![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/ap.config.png)