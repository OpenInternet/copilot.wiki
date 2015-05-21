# Testing
"Notes for self until automated test harness can be built."

## Installation
* Install device specific image from [Offensive Security's downloads page](https://www.offensive-security.com/kali-linux-vmware-arm-image-download/#)
* Download the co-pilot_installer
* Checkout testing branch on installer here
* run prepare_co-piot
* go to /home/www/copilot/
* check out any testing branch here
* restart device
* Run ```supervisorctl status``` to check that all services are online


## Create AP
With no plugins activated
#### On Device 
* Run ```supervisorctl status``` to check that create_ap is online

#### With Client
* Ensure that the access point is up and accepts clients
* Ensure that the client can access the internet
* Go to 192.168.12.1:8080 and ensure that configuration page loads
* Go to 192.168.12.1:8080/profiles and ensure that you get redirected to configuration page
* Fill in configuration page using a different access point name
* Ensure that access point comes up at end of configuration page
* connect to new access point

