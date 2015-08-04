**Table of Contents**



## Access Point is Missing

"I did everything correctly, but there is still no co-pilot access point."

### Check if device is starting properly

On many embedded devices (especially Raspberry Pi from my tests) if there is not enough power going to the wireless dongle it will enter a boot/reboot loop that requires a restart. 

This can be checked by plugging the device into a monitor and restarting it. If the device continues outputting start up text for an extended period of time it may be this. Try removing the dongle and restarting the device. If it starts up properly when this occurs this may be your problem. 

**Possible Fixes**

* Try plugging the dongle into a different usb.
* If powering the device from your computers USB, try plugging the power directly into a power socket using a usb charger.