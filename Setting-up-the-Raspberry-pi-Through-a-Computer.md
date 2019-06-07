In order to set up the Raspberry Pi, some steps must be followed:
1. Flash the Raspbian Stretch Lite OS image onto a MicroSD card with a capacity equal or bigger than 16Gb. This step can be easily done as follows:
   - Download the Raspbian Stretch Lite OS image into a computer using this [link](https://downloads.raspberrypi.org/raspbian_lite_latest) 
   - Plug the SD card into the computer and format it if not recognized. The formatting of the card can be done using the file explorer in [Windows](https://www.lifewire.com/format-sd-card-using-windows-4128719) or the disk management utilities present in [MAC](https://support.apple.com/en-us/HT208496) or Linux distributions such as Ubuntu;
   - Install Raspbian into the card using a flashing tool such as [Balena Etcher](https://www.balena.io/etcher/). Follow the in-tool guide in the process;
   - Take the SD card off the computer and then plug it again.

2. Now, you are going to need to manipulate some files. Programs such as [Sublime Text](https://www.sublimetext.com/) can be used for the process. Create a blank file called ssh (no extension) and save it to the root of the MicroSD card with the flashed image. Then, create a _wpa_supplicant.conf_ file which allows the raspberry to connect to a wifi network when it turns on (The user MUST PAY CLOSE ATTENTION for different encodings in this file as it cannot be loaded after been open with certain tools like the Apple notepad. Sublime Text is a valid option to consider for editing text while executing the current and following steps). The _wpa_supplicant.conf_ file can be set as:

```bash
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP
    =netdev
update_config=1
country=<your country code>


# home network; allow all valid ciphers
network={
         ssid="<your network name>"
       	 scan_ssid=1
         key_mgmt=WPA-PSK
         psk="<your network password>"
}
```
, where `<your country code>` should be replaced with the code of the user's country (for example _PT_ for Portuguese users or _USA_ for North American users); `<some network name>` should be replaced with the WPA-PSK key for the network where the robot is going to be connected and `<some network password>` should be replaced with the password for the network where the robot is going to be connected; The default key and password of the network can be generally found in a label positioned in the back or bottom of the router.


3. Depending on the network, it might be necessary to assign a static IP to the Raspberry pi, which requires adding these lines to the OS file _etc/dhcpcd.conf_. **This step is optional**:
```bash
interface wlan0
static ip_address= <static ip address>
static routers= <router address>
static domain_name_servers= <dns address>
```
, where `<static ip address>` should be replaced with the ip adress you would like the robot to have; `<router address>` should be replaced with the address of the router and `<dns address>` should be replaced with the address of the domain name server you want to use. For example, google's DNS IPs are 8.8.8.8 and 8.8.4.4 according to [this support page](https://developers.google.com/speed/public-dns/docs/using).

4. Plug the SD card in the Raspberry Pi and continue to the next setup phase: [Configuring YOLO in the Raspberry pi](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Configuring-YOLO-in-the-Raspberry-pi).
