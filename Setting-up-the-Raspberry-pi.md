In order to set up the Raspberry Pi, some steps must be followed:
1. First, flash the Raspbian Stretch Lite OS image onto a MicroSD card with a capacity equal or bigger than 16Gb (a guide to doing so is provided [here](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)) and follow a headless setup;
2. Expand your filesystem to include all available space on your Micro-SD card by executing the command `sudo raspi-config` and selecting _Advanced Options/Expand Filesystem_. After this, the Raspberry should be rebooted;
3. Create a blank file called ssh (no extension) and copy it to the root of the MicroSD card with the flashed image. Moreover, copy to that MicroSD card a _wpa_supplicant.conf_ file which allows the raspberry to connect to a wifi network when it turns on (The user MUST PAY CLOSE ATTENTION for different encodings in this file as it cannot be loaded after been open with certain tools like the Apple notepad. Sublime Text is a valid option to consider for editing text while executing the current and following steps). The _wpa_supplicant.conf_ file (depends but usually) contains:

```bash
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP
    =netdev
update_config=1
country=yourcountrycode

# home network; allow all valid ciphers
network={
         ssid="<some network name>"
       	 scan_ssid=1
         key_mgmt=WPA-PSK
         psk="<some network password>"
}
```
4. Depending on the network, it might be necessary to assign a static IP to the Raspberry pi, which requires adding these lines to the OS file _etc/dhcpcd.conf_:
```bash
interface wlan0
static ip_address= <static ip address>
static routers= <router address>
static domain_name_servers= <dns address>
```


