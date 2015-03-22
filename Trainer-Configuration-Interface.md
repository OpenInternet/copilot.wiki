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
