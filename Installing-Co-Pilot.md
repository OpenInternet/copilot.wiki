Co-Pilot is installed on an ODROID-U3 (current testing device) in __________ steps.

  1) Download a [pre-built Kali-Linux ARM build](https://www.kali.org/downloads/) for your device or build your own Kali-Linux image using the [Kali-Arm Build scripts](https://github.com/offensive-security/kali-arm-build-scripts) on a existing Kali device.

  2) [Load your Kali-Linux image onto an SD-card.](http://odroid.us/mediawiki/index.php?title=Step-by-step_Ubuntu_SD_Card_Setup) and plug it into your ODROID-U3.

  3) On your personal computer, start [sharing your wireless internet connection over your ethernet connection](https://help.ubuntu.com/community/Internet/ConnectionSharing).

4) Connect your ODROID-U3 device to your personal computer using an ethernet cable.

5) Plug a wireless antenna (testing is using the TP-LINK TL-WN722N) into the ODROID-U3.

6) Turn on your ODROID-U3.

7) On your personal computer, download the "co-pilot-ansible" repository using git.

```
git clone --recursive https://github.com/OpenInternet/co-pilot-ansible.git
```

8) On your personal computer, install ansible.

```
sudo apt-get install ansible
```

9) On your personal computer, run the co-pilot-ansible installation script.

```
cd co-pilot-ansible
./setup-co-pilot
```

10) Once this has completed, restart the ODROID-U3.