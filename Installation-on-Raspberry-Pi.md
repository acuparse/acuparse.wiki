# Installation of Acuparse on Raspberry Pi

## What is a Raspberry Pi

Raspberry Pi's are a small single board microcomputer, that are fairly inexpensive (most kits are under 40USD) and are powerful enough to run Acuparse sufficiently. The OS used in this document will be Raspbian Stretch Lite (a version of Debian Linux). Standard Raspbian Stretch can also be used, if you are wanting a full X-Windows based environment, but this will also add memory and processing overhead that can impact the overall performance.

The two current versions of Raspberry Pi that are available are the Raspberry Pi Zero W (RPi0W) and the Raspberry Pi 3 (RPi3). While the RPi0W will work, its not recommended for performance reasons and limited ports (a single MicroUSB port and built in WiFi). The RPi3 performs very well, and also provides 4 standard USB 2.0 ports and a built in 10/100 Mbps ethernet port and WiFi.  

## Overview of the set up

### Hardware

Here is a parts list. 

* Raspberry Pi 3
* MicroUSB power supply (2.1A or higher, a powered USB hub can also work)
* Case (Optional but recommended)
* MicroSD card (16GB or 32GB, Class 10 recommended)
* USB Ethernet adapter (optional if you want a wired connection to your router instead of WiFi)
* Acurite SmartHub or Acurite Access

RPi3 kits can be purchased from sites such as Amazon that include the Pi, power supply, case, and even MicroSD card.  Here are some Amazon links for the items above:

* [Raspberry Pi 3 Kit](http://a.co/hE9ceb2) - Includes Pi, Power Supply, and Case
* [32 GB MicroSD](http://a.co/aHlZaCZ)
* [USB Ethernet Adapter](http://a.co/41NxQsi) - This is optional if you want a wired connection to your router instead of WiFi

### Physical set up

The SmartHub will be connected directly to the RPi3 via an ethernet cable to the RPI3's built in ethernet port.  The RPi3 will then connect to your local LAN either via the built in WiFi, or 
