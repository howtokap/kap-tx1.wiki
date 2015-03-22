This page describes how to install the Arduino IDE for the first time, how to install the necessary libraries and add-ons for this project, and how to build and download the project code.

The overall process is fairly straighforward:
* Install the Arduino IDE.
* Install GFX and SHARP Memory Display libraries from Adafruit.
* Install support for Sparkfun's Pro Micro Arduino.
* Download the project files 
* Compile the project and download code to the target system.

Someone with experience developing software might find the above instructions sufficient.  But in order to make this project available to non-programmers, the instructions below provide step-by-step instructions with links to the relevant components.

### Download the Arduino IDE

* Visit the home page for Arduino: http://www.arduino.cc/
* Click the Download link in the menu bar near the top of the page.
* Select the appropriate installer for your operating system.  Download it.

I recommend using the most current version available.  At the time of this writing, March 2015, this is 1.6.1

### Install Arduino

Use the Getting Started instructions found on Arduino's site to install the software: http://arduino.cc/en/Guide/HomePage

There are links there for Windows, Mac and various linux distributions.  Use whichever one applies to your case.

**Note: The rest of this section applies to linux installations.  Please skip it if you are using Windows or Mac.**

Installing for linux (and Ubuntu 14.04 in particular, which I use) is a little more complicated than you might expect.  This is due to the fact that you have to install an older version first, then update the installation with the package downloaded earlier.  So here are the detailed steps I followed:

```bash
sudo apt-get install arduino arduino-core
arduino
```
At this point you will see a dialog box asking if you want to add your user to the dialout group.  Click 'add'.  This gives your user id permission to open the serial port, which is key to downloading code later.

```bash
cd ~/Downloads  # where you saved the downloaded Arduino files
tar xf arduino-1.6.1-linux64.tar.xz        # use the name of the file you downloaded
cd /usr/share
sudo mv arduino arduino-old                # move the old stuff out of the way
sudo mv ~/Downloads/arduino-1.6.1 arduino  # use name based on the version you downloaded
cd /usr/bin
sudo mv arduino arduino-old                # move old executable out of the way
sudo ln -s /usr/share/arduino/arduino arduino  # create link to new executable
```
Now would be a good time to log out and log back in so that dialout group setting takes effect.

### Launch Arduino

* Launch the Arduino IDE

You should now see the Arduino IDE Window with a new, blank "sketch" (program).

### Download and Install GFX libraries

TODO.

### Download the kap-tx1 project files

### Compile the code (test build)

### Download and Install Sparkfun Pro Micro support

### Install USB Driver for Arduino Pro Micro (Windows only)

### Compile and Download to Sparkfun Pro Micro

Good Luck!