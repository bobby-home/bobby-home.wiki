## Burn the Raspbian image
I'm using [balena](https://www.balena.io/etcher/) to burn my images.

1. Download Raspbian image (please go to raspberry pi official website).
2. Burn the image on your sd card (:warning: choose the right disk, triple check)

So know we have the raspbian os ready to go!

## WiFi
To add network info you need to create a second text file called `wpa_supplicant.conf` and place that in the root of the boot SD as the `ssh` file.

```
country=FR
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
    ssid="Your SSID"
    psk="YourWPAPassword"
    key_mgmt=WPA-PSK
}
```