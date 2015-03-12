## Co-Pilot installation on an ODROID-U3 (current testing device)

Co-Pilot is still in its **ALPHA stages**. Installation does not create a working device.

Installation is currently only working on a ODROID-U3 device. 

### Installing the underlying system.

* Download a [pre-built Kali-Linux ARM build](https://www.kali.org/downloads/) for your device or build your own Kali-Linux image using the [Kali-Arm Build scripts](https://github.com/offensive-security/kali-arm-build-scripts) on a existing Kali device.

* [Load your Kali-Linux image onto an SD-card.](http://odroid.us/mediawiki/index.php?title=Step-by-step_Ubuntu_SD_Card_Setup) and plug it into your ODROID-U3.

* Enable password only SSH access to your Co-Pilot Device.

```
#Install the ssh server
apt-get install openssh-server
# Make ssh survive reboots
# remove run levels for SSH
update-rc.d -f ssh remove
# load the default SSH run level
update-rc.d -f ssh defaults
# Add password only ssh login to your device
echo "PasswordAuthentication yes" >> /etc/ssh/sshd_config
```

### Installing and Configuring the Co-Pilot system

* On your personal computer, install ansible and sshpass

```
sudo apt-get install ansible 
sudo apt-get install sshpass
```

* On your personal computer, start [sharing your wireless internet connection over your ethernet connection](https://help.ubuntu.com/community/Internet/ConnectionSharing).

* Connect your ODROID-U3 device to your personal computer using an ethernet cable.

* Plug a wireless antenna (testing is using the TP-LINK TL-WN722N) into the ODROID-U3.

* Turn on your ODROID-U3.

* On your personal computer, download the "co-pilot-ansible" repository using git. 
``` 
git clone --recursive https://github.com/OpenInternet/co-pilot-ansible.git
```

* On your personal computer, install ansible. 
```
sudo apt-get install ansible
```

* On your personal computer, run the co-pilot-ansible installation script.
```
cd co-pilot-ansible
./setup-co-pilot
```

* Once this has completed, restart the ODROID-U3.