## Co-Pilot installation on an Beagle Bone Black (current testing device)

Co-Pilot is still in its **BETA stages**. 

### Installing the underlying system.

* Download a [pre-built Kali-Linux ARM build](https://www.kali.org/downloads/) for your device or build your own Kali-Linux image using the [Kali-Arm Build scripts](https://github.com/offensive-security/kali-arm-build-scripts) on a existing Kali device.

* [Load your Kali-Linux image onto an SD-card.](http://odroid.us/mediawiki/index.php?title=Step-by-step_Ubuntu_SD_Card_Setup) and plug it into your Device.

### Installing and Configuring the Co-Pilot system

* On the co-pilot device clone the co-pilot installation repository. (There is an installation branch of co-pilot's main repository where we are integrating this branch. But, it is not done yet.)

```
https://github.com/OpenInternet/co-pilot_installation.git
```

* Run the installation script from that repository.

```
cd  co-pilot_installation
./prepare-co-pilot
```

* Restart Co-Pilot

```
shutdown -r 0
```