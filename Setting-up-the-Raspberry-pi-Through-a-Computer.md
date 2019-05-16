In order to set up the Raspberry Pi, some steps must be followed:
1. Flash the Raspbian Stretch Lite OS image onto a MicroSD card with a capacity equal or bigger than 16Gb and follow a headless setup. This setup can be easily done as follows:
- Download the Raspbian Stretch Lite OS image using this [link](https://downloads.raspberrypi.org/raspbian_lite_latest) 
- Plug the SD card and format it if not recognized. The formatting of the card can be done using the file explorer in Windows or the disk management utilities present in MAC or linux distributions such as Ubuntu;
- Install the OS into the card flashing tool such as Balena Etcher using this [link](https://www.balena.io/etcher/). Follow the in-tool guide in the process.

2. Create a blank file called ssh (no extension) and save it to the root of the MicroSD card with the flashed image. Then, create a _wpa_supplicant.conf_ file which allows the raspberry to connect to a wifi network when it turns on (The user MUST PAY CLOSE ATTENTION for different encodings in this file as it cannot be loaded after been open with certain tools like the Apple notepad. Sublime Text is a valid option to consider for editing text while executing the current and following steps). The _wpa_supplicant.conf_ file (depends but usually) contains:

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
3. Depending on the network, it might be necessary to assign a static IP to the Raspberry pi, which requires adding these lines to the OS file _etc/dhcpcd.conf_. **This step is optional**:
```bash
interface wlan0
static ip_address= <static ip address>
static routers= <router address>
static domain_name_servers= <dns address>
```


