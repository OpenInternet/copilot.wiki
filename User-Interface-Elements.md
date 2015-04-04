## Pages

### Welcome to Co-Pilot

This is the first page displayed when you connect to the local IP address in order to begin setting up Co-Pilot.
![](file:///C:/Users/mdeblois/Documents/Projects/GX1486-PV_Knight%20Foundation/Wire%20Frames/Wire%20Frames_01/slide_01_welcome%20to%20copilot.PNG)

### Setup Trainer Password

This page assists the user in setting up the trainer password or *admin* password for Co-Pilot so they are able to access the trainer interface.

### Access Point Name and PW Setup

This page enables the trainer to setup a unique access point name and password for their training. By connecting to this access point, the trainees are then able to access the censorship environment. 

### Create First Rule

Explains what a 'rule' is in the Co-Pilot environment and how to create one.

### Create Profile

Explains to users how to combine rules together to create a 'profile'.

### Reset Page

Resetting Co-Pilot is no longer necessary and this page will be omitted.

### Login

Once Co-Pilot has been set-up, this is the login interface the trainer will see once connecting to the local IP.

### Menu

After the trainer logs in to Co-Pilot, the main menu appears with three options: new profile, load profile, and admin configuration.

[Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/admin.py#L12-L26)


[HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/menu.html)

### New Profile

This is where the trainer will be able to create a rule or set of rule sets, while testing them out. Once the trainer is satisfied with the rule combinations they have created they are then able to save locally or to a USB.

[Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L16-L41)

[HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/prof_new.html)

### Save Profile

This page allows the trainer to enter in a name and description for their newly created profile.

### Edit Profile


[Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L44-L70)

[HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/profile_edit.html)

### Currently Applied Profile

[Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L74-L88)

[HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/profile_applied.html)

### Load Profile

This page allows trainers to load previously saved profiles from their local drive or USB.

[Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/profile.py#L97-L103)

[HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/profile_load.html)
### Initial Configuration

[Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/config.py#L13-L28)


[HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/initial_config.html)

### Admin Configuration

The admin configuration page allows the trainer to change the access point name and password, as well as the trainer password.

[Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/config.py#L32-L52)


[HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/admin_config.html)

### Log-In Page

[Code for the flask "view"](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/views/admin.py#L12-L26)

[HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/login.html)

### Current Profile

The currently *active* profile. This page will display the profile that is currently being run on the Co-Pilot box.

#### Not found (404)

[HTML/jinja2 Template](https://github.com/OpenInternet/co-pilot/blob/73551521eefcdad68d072ca37f45441016c36bca/copilot/templates/404.html)