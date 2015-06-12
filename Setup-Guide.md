# Co-Pilot Configuration Guide

## BeagleBone Black Edition

### What You Will Need

- SD Card with Co-Pilot Installed
We recommend a 8-16GB class 4 SD card. You can [download the latest Co-Pilot image on our releases page](https://github.com/OpenInternet/co-pilot/releases) and use the [Raspberry-Pi installation instructions](https://www.raspberrypi.org/help/noobs-setup/) to load it on to your SD card.

*You can install Co-Pilot on a variety of unsupported devices by following the [installation instructions](https://github.com/OpenInternet/co-pilot/wiki/Install-Guide).*

- Wireless Antenna
We recommend a [TP-LINK TL-WN722N External Wireless Adapter](http://www.amazon.com/TP-LINK-TL-WN722N-Wireless-Adapter-External/dp/B002SZEOLG)

- BeagleBone Black w/ Power Supply
These instructions are for the [BeagleBone Black version of Co-Pilot.](https://www.adafruit.com/products/1996)

- A wireless enabled personal computer, phone, or tablet

### Step 1: Attach Wireless Antenna and Ethernet to Co-Pilot

![BeagleBone Black Being connected to an antenna and ethernet jack](https://raw.github.com/wiki/openinternet/co-pilot/images/bbb_eth.png)


### Step 2: Plug in your devices power supply.

![BeagleBone Black Being connected to power](https://raw.github.com/wiki/openinternet/co-pilot/images/bbb_power.png)

- Wait 60 seconds for Co-Pilot to power up.

### Step 3: Connect your personal device to the 'copilot' access point

- Connect to the **copilot** access point.
- Type in the password **copilot_pass**.

### Step 4: Open a web browser and enter **copilot.local:8080**
You are now at the co-pilot page.

![Browser accessing the copilot trainer interface](https://raw.github.com/wiki/openinternet/co-pilot/images/browser_copilot_url.png)

### Step 5: Fill out the initial configuration page

- Access Point Name
This is the name you would like the Co-Pilot access point to advertise. This will be the wireless network name that you and students use to access Co-Pilot.

- Access Point Password
This is the password that will have to be typed in to connect to the Co-Pilot access point. Once you have filled out this field, repeat the password in the "Confirm Password" text box below it.

- Co-Pilot Password
Type in a password that will allow you to access the Co-Pilot interface. This password will be required to create and configure Co-Pilot to create censorship environments. Once you have filled out this field, repeat the password in the "Confirm Password" text box below it.

**NOTE: The setting on this page take place immediately. Once you have submitted this page you will have to reconnect to the wireless access point using the *Access Point Name* and *Access Point Password* you entered here to continue using co-pilot.**

### Step 6: Create a new "profile" (OPTIONAL)

- Under the menu choose the **new** item.
- target
- action
- sub-target
- Save
- Choose Co-Pilot

### Step 7: Load a profile (OPTIONAL)

- Under the menu choose the **load** item.
- ...

### Step 8: Edit your current profile (OPTIONAL)

- Under the menu choose the **edit** item.
- ...


### Step 9: Download your current profile (OPTIONAL)

- Under the menu choose the **edit** item.
- ...


### Step 10: Upload a profile (OPTIONAL)

- Under the menu choose the **load** item.
- ...


### Step 11: Change the wireless password students will use to access co-pilot (OPTIONAL)
**NOTE: This activity will require you to reconnect to the access point when you have finished.**

- Under the menu choose the **config** item.
- click on configure
- In the "AP password" text box type in the new password
- re-type the password in the confirmation text box directly below the "AP password" text box.
- click the save button at the bottom of the page.
- Type your current "Co-Pilot Password" in the text box that appears and click the submit button.
- Congratulations! You have changed the access point password.
- You will now need to disconnect from the access point and re-connect with the new password.

### Step 9: Check the current status

- Under the menu choose the **status** item.
- The current access-point name that co-pilot is advertising will be shown next to the "__________" option
- The profile that is currently in use will be shown next to the "__________" option
