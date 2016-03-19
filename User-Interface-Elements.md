## Pages

### Initial Setup

* This page enables the trainer to setup a unique access point name and password for their training. By connecting to this access point, the trainees are then able to access the censorship environment. 

* This page assists the user in setting up the trainer password or *admin* password for Co-Pilot so they are able to access the trainer interface.

![Image of trainer setup](https://raw.github.com/wiki/openinternet/co-pilot/images/v1_config_initial.png)

* [Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/config.py#L13-L28)

* [HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/initial_config.html)

### Login

Once Co-Pilot has been set-up, this is the login interface the trainer will see once connecting to the local IP.

### New Profile

This is where the trainer will be able to create a rule or set of rule sets, while testing them out. Once the trainer is satisfied with the rule combinations they have created they are then able to save locally on CoPilot or download to their device.

![New Profile](https://raw.github.com/wiki/openinternet/co-pilot/images/v1_profile_new.png)
![New Profile](https://raw.github.com/wiki/openinternet/co-pilot/images/v1_profile_filled_out.png)

* [Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L16-L41)

* [HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/prof_new.html)


### Edit Profile

The "Edit Profile" page is essentially the same as the new profile page. It is just populated with the current profile.

![edit Profile page](https://raw.github.com/wiki/openinternet/co-pilot/images/profile_edit.png)
![edit Profile page](https://raw.github.com/wiki/openinternet/co-pilot/images/profile_edit_popup.png)

* [Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L44-L70)

* [HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/profile_edit.html)

### Load Profile

This page allows trainers to load previously saved profiles from their local drive or USB.

![Load Profile page](https://raw.github.com/wiki/openinternet/co-pilot/images/profile_load.png)
![Load Profile page](https://raw.github.com/wiki/openinternet/co-pilot/images/_profile_popup.png)


* [Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L97-L103)

* [HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/profile_load.html)

### Admin Configuration

The admin configuration page allows the trainer to change the access point name and password, as well as the trainer password.

![Image of settings](https://raw.github.com/wiki/openinternet/co-pilot/images/settings.png)
![Image of settings](https://raw.github.com/wiki/openinternet/co-pilot/images/settings_popup.png)

* [Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/config.py#L32-L52)

* [HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/admin_config.html)

### Log-In Page

* [Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/admin.py#L12-L26)

* [HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/login.html)

#### Error

The error page for when something goes wrong with co-pilot.

![error page](https://raw.github.com/wiki/openinternet/co-pilot/images/error.png)

#### info

An info page that gives the current status of the co-pilot device.

![information page](https://raw.github.com/wiki/openinternet/co-pilot/images/info.png)

#### plugins

An page that displays all the current co-pilot services and allows the trainer to restart them if they are acting up. 

![plugins page](https://raw.github.com/wiki/openinternet/co-pilot/images/plugins.png)

#### Not found (404)

* [HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/404.html)