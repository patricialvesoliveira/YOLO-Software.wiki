Now that the raspberry pi is configured, the project code along with some additional imported libraries must be installed. As our software was developed in Python (v 2.7), the code and packages can be easily installed the following way:

1. Connect the power USB cable of the robot to either a computer or a power bank. Let it automatically boot and connect to the Wi-Fi network. The raspberry pi is connected when the green light on the board is stable.

2. Now, we need to acquire the IP address of the robot. The IP can be acquired through the router's administration console, more specifically checking its ARP list. The link for the router's administrators console along with the credentials is usually located in one of the stickers present in the router. However, the specifics for this step will vary according to the router.

3. Connect to the raspberry pi through SSH using its IP address. If using a Macintosh or a Linux distribution open the terminal and enter the following command: `ssh <robot_ip> -l pi`. If using Windows, connect to the Pi through SSH using programs such as [PUTTY](https://www.putty.org/). In addition, the [Sublime Text](https://www.sublimetext.com/) plug-in [Sublime SFTP](https://wbond.net/sublime_packages/sftp/installation) can be used to easily transfer and edit the files through SSH.
If a connection cannot be established, verify if the IP is not already saved as a known connection. To remove the IP from the known connections, write this terminal command: `ssh-keygen -R <IP address>` (where <IP address> is the robot IP address). If using Windows, delete the entries related to the IP address in the PuTTY registers under the registered directory `HKEY_CURRENT_USER\SoftWare\SimonTatham\PuTTY\SshHostKeys`.

4. Expand your filesystem to include all available space on your Micro-SD card by executing the command 
`sudo raspi-config` 
and selecting _Advanced Options/Expand Filesystem_. After this, the Raspberry should be rebooted.

5. Re-connect to the Raspberry-Pi. Update and upgrade the OS to the latest version:

```bash
   sudo apt-get update;
   sudo apt-get upgrade
```

6. Install pip (the Python's package manager):

```bash
   sudo apt-get install python-pip
```

7. Install the YOLO required packages:

```bash
   sudo apt-get install python-numpy

   sudo pip install colour

   #scipy cannot be installed via pip install
   #due to some package limitations
   sudo apt-get install python-scipy

   #same limitation as for scipy
   #installed in order to use package cv2
   #in the machine learning scripts
   sudo apt-get install python-opencv

   sudo pip install pytweening
   sudo pip install evdev
```


8. Clone the Neopixel drivers from git and install them:

```bash
   sudo apt-get install build-essential python-dev git scons swig

   git clone https://github.com/jgarff/rpi_ws281x.git;
   cd rpi_ws281x;
   sudo scons;
   cd python;
   sudo python setup.py install
```


9. Re-update the OS packages to the latest version:

```bash
   sudo apt-get update
```

10. _Take a deep breath, you are almost done ;)_ 

11. Go back to your `home` sub-directory. Clone the YOLO project to the device. The project files are available in [GitHub](https://github.com/patricialvesoliveira/YOLO-Software).

```bash
   cd ../..
   git clone https://github.com/patricialvesoliveira/YOLO-Software.git
```

12. Enter the `Examples` directory and execute one of the provided API use cases: 
```bash
   cd YOLO-Software/Examples
   sudo python examplehelloWorld.py
```
To start the example, click on the touch sensor of YOLO. If no error is detected, **congratulations, you made it!**

In the next wiki sections, you can explore more [examples](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Examples) of characters that were created by us. You can also use the [API documentation](https://github.com/patricialvesoliveira/YOLO-Software/wiki/API-Documentation) to create your own characters. If you want to have a creativity-stimulating robot, you can choose between one of the following [social behaviors](https://github.com/patricialvesoliveira/YOLO-Software/wiki/PersonalityProfile) (Chatty, Aloof, or Harmonious) that already have creativity techniques implemented.

Enjoy!