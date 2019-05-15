Now that the Raspberry Pi is configured, the project code along with some additional imported libraries must be installed. As our software was developed in Python (v 2.7), the code and packages can be easily installed the following way:

1. Connect to the Raspberry Pi through SSH (using its IP address). Its IP address can be checked for example in the MAC Bindings section of the router administration console. To directly connect to the Pi through SSH in Windows, programs such as PUTTY can be used. A PUTTY screenshot is provided below. In addition, WinSCP can be used to easily transfer the files through SSH.

![PUTTYScreenshot](https://github.com/patricialvesoliveira/YOLO-Software/wiki/images/PUTTYScreenshot.png)

2. Expand your filesystem to include all available space on your Micro-SD card by executing the command 
```bash
   sudo raspi-config;
``` 
and selecting _Advanced Options/Expand Filesystem_. After this, the Raspberry should be rebooted;

3. Update and upgrade the OS to the latest version:

```bash
   sudo apt-get update;
   sudo apt-get upgrade;
```

4. Install pip (the Python's package manager):

```bash
   sudo apt-get install python-pip
```

5. Install the numpy package:

```bash
   sudo apt-get install python-numpy
```

6. Install the color package:

```bash
   sudo pip install colour
```

7. Re-update the OS packages to the latest version:

```bash
   sudo apt-get update;
```

8. Clone the Neopixel drivers (Python wrapper for the robot's LEDs) from git and install them:

```bash
   sudo apt-get install build-essential python-dev git scons swig;
   git clone https://github.com/jgarff/rpi_ws281x.git;
   cd rpi_ws281x;
   sudo scons;
   cd python;
   sudo python setup.py install;
```

9. Clone the YOLO project to the device. The project files are available in [GitHub](https://github.com/patricialvesoliveira/YOLO-Software).

```bash
   git clone https://github.com/patricialvesoliveira/YOLO-Software.git;
```

10. Congratulations! You are ready to use our API, namely to create your own characters. The next wiki sections (
[API Documentation](https://github.com/patricialvesoliveira/YOLO-Software/wiki/API-Documentation) 
and
[Examples](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Examples) 
) detail our API's modules and present some example characters.