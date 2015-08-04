**Table of Contents**



## Access Point is Missing

"I did everything correctly, but there is still no co-pilot access point."

### Check if device is starting properly

On many embedded devices (especially Raspberry Pi from my tests) if there is not enough power going to the wireless dongle it will enter a boot/reboot loop that requires a restart. 

This can be checked by plugging the device into a monitor and restarting it. If the device continues outputting start up text for an extended period of time it may be this. Try removing the dongle and restarting the device. If it starts up properly when this occurs this may be your problem. 

**Possible Fixes**

* Try plugging the dongle into a different usb.
* If powering the device from your computers USB, try plugging the power directly into a power socket using a usb charger.

### Check if the create_ap service is properly running

#### SupercisorCtl
Check the uptime of the create_ap service from the supervisor daemon
```
supervisorctl status
```

The output will be a list of services, their current status, their pid, and their uptime. If create_ap is STOPPED, or has a different runtime (usually in the 1-10 second range) than the other services it has most likely failed and the supervisorctl is trying, or given up on trying, to restart it.

#### Check the process

```
ps -ef |grep create
```

The output should include something like the following.

```
/bin/bash /use/bin/create_ap wlan0 eth0 copilot copilot_pass
```

This output can be parsed as such:

|environment | script|interface to create wireless on|interface to pull internet from| AP name| Ap password|
|---|---|---|---|---|---|
| /bin/bash | /use/bin/create_ap | wlan0 | eth0 | copilot | copilot_pass|



## Check the logs
Get the log messages from create_ap. These will show you any errors as well as the standard output of the create_ap service.

```
cat /var/log/supervisor/create_ap-stderr*
cat /var/log/supervisor/create_ap-stdout*
```
