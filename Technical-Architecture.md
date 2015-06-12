
![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/censorship_flow_overview.png)

## Configuration Interface

The co-pilot will have a administrative interface that will allow a trainer to customize the type of censorship that they are running on the device. The current user interface is being implemented using [flask](http://flask.pocoo.org/). This lightweight framework will allow us to quickly modify the front end and add back-end functionality. This work is being done in the [main co-pilot respository](https://github.com/OpenInternet/co-pilot).


![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/trainer_config_interface.png)

### Interfaces:

### Password Page

  * password text box
  * confirm password text box
  * Submit button

### Main page

  * Configure Co-Pilot Button
  * Create New Profile button
  * Load Profile Button

### configuration interface

  * Set/change access Point Name Text box
  * Set/change User (Access Point) Password text box
  * Confirm User (Access Point) Password text box
  * Set/change Trainer Password text box
  * Confirm Trainer Password text box
  * Submit Button
  * Cancel button

### New Profile Creation Interface

  * Customize Rule or Profile (Modify Target and/or Action dropdowns and text fields) Per rule
  * Add Rule button
  * Delete Rule button
  * Delete Profile button
  * Save Profile Button
  * Enable/diable Profile Toggle

### Save profile/rule page

  * Name Text box
  * Description Text box
  * Save Profile Button
  * Save Profile to USB button
  * Cancel Button

### Load profile Page

  * Profile list
    * profile name & profile "overview" text
  * Load Profile
  * Load Profiles from USB
  * Cancel button

### On-Page Help

  * Each page will contain a help button that shows what each object does
  * A live tutorial will exist that shows how to use the co-pilot (possibly)

### Status Bar

  * Ethernet not connected alert symbol and warning text


## Plugins

#### DNS

In the latest co-pilot prototype DNS based blocking is provided by  running [dnschef](https://thesprawl.org/projects/dnschef/) persistantly using a [init script](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/chef.conf) and then having it [check](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/chef.conf#L33-L36) for a [external configuration file](https://thesprawl.org/projects/dnschef/#external-definitions-file) when restarting. This allows co-pilot to [set a dns blocking profile and then restart dnschef to initialize it.](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/models.py#L160-L174)

![Image of censorship system](https://raw.github.com/wiki/openinternet/co-pilot/images/dnschef.png)

### Access Point Creation

The co-pilot needs to be easy for many trainees to use. As such, we have decided that the co-pilot should put out a wireless access point for students to connect to. The access point was initialized and made configurable through the use of the [create_ap](https://github.com/OpenInternet/create_ap) program. The access point is initially started using an [init script.](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/create_ap.init) When this init script runs it [looks for a configuration file](https://github.com/OpenInternet/co-pilot_installation/blob/706644a1c258f10289e0756a0521203b998389de/templates/create_ap.init#L35-L39), if that file exists it will run the command from that file. Co-pilot [creates this configuration file](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/models.py#L104-L111) and restarts create_ap when it changes the ap settings.

![Image of trainer configuration interface](https://raw.github.com/wiki/openinternet/co-pilot/images/ap.config.png)