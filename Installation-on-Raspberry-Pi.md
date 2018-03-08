# Installation of Acuparse on Raspberry Pi

## What is a Raspberry Pi

Raspberry Pi's are a small single board microcomputer, that are fairly inexpensive (most kits are under 40USD) and are powerful enough to run Acuparse sufficiently. The OS used in this document will be Raspbian Stretch Lite (a version of Debian Linux). Standard Raspbian Stretch can also be used, if you are wanting a full X-Windows based environment, but this will also add memory and processing overhead that can impact the overall performance.

The two current versions of Raspberry Pi that are available are the Raspberry Pi Zero W (RPi0W) and the Raspberry Pi 3 (RPi3). While the RPi0W will work, its not recommended for performance reasons and limited ports (a single MicroUSB port and built in WiFi). The RPi3 performs very well, and also provides 4 standard USB 2.0 ports and a built in 10/100 Mbps ethernet port and WiFi.  

## Overview of the set up

### Parts List

* Raspberry Pi 3
* MicroUSB power supply (2.1A or higher, a powered USB hub can also work)
* Case (Optional but recommended)
* MicroSD card (16GB or 32GB, Class 10 recommended)
* MicroSD to SD card adapter
* USB Ethernet adapter (optional if you want a wired connection to your router instead of WiFi)

In addition to the above parts, you will need an Acurite SmartHub or Acurite Access, and a computer with a SD card reader (either built in or a USB adapter. This is for the initial set up of the MicroSD card).

NOTE: RPi3 kits can be purchased from sites such as Amazon that include the Pi, power supply, case, and even MicroSD card.  Here are some example Amazon links for the items above:

* [Raspberry Pi 3 Kit](http://a.co/hE9ceb2) - Includes Pi, Power Supply, and Case
* [32 GB MicroSD with SD adapter](http://a.co/aHlZaCZ)
* [USB Ethernet Adapter](http://a.co/41NxQsi) - This is optional if you want a wired connection to your router instead of WiFi

### Hardware set up description

The SmartHub or Access will be connected directly to the RPi3 via an ethernet cable to the RPI3's built in ethernet port.  The RPi3 will then connect to your local LAN either via the built in WiFi, or via a wired ethernet cable to your router using a USB Ethernet adapter. The RPi3 will be "headless" (i.e. no monitor, keyboard, or mouse attached) in this setup.

## Installation

### Install Raspbian Stretch Lite onto MicroSD

Follow this guide for setting up your MicroSD card: [Install Raspbian Stretch Lite Headless](https://medium.com/@danidudas/install-raspbian-jessie-lite-and-setup-wi-fi-without-access-to-command-line-or-using-the-network-97f065af722e). This guide is for a Raspberry Pi Zero W, but will work fine for setting up the Raspberry Pi 3. I do recommend when doing the wpa_supplicant file, that you add a new line with scan_ssid=1 that is between the ssid= and psk= lines. If you are going to connect your Pi directly with a wired network cable (not using WiFi), then you can skip the wpa_supplicant file creation altogether.  Also, if you are using a Windows computer to connect to your Pi, you will need to [Download PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for the terminal program to access it via SSH. For most modern PC's you will choose the 64bit MSI Windows Installer, and then double click / run the downloaded file to install PuTTY.

### Pi networking setup

Now we need to do some setup of the networking on the Pi. In a terminal window connected to your Pi, do the following command:

`sudo apt-get update && sudo apt-get -y install dnsmasq`

If you are going to use a wired connection for your LAN, make sure the ethernet adapter is connected at this time.

Now, we need to determine the network adapter names. Run the following command on your Pi:

`ifconfig`

Look at the left most column for the names of your adapters. Wired network adapters will have names similar to eth0 and eth1.  WiFi will have a name similar to wlan0. (NOTE: Depending on initial configuration, sometimes the names will be longer and include the MAC address for the device).  In our set up, eth0 will be the built in network port on our Pi and where we will plug in the SmartHub or Access. If you are using WiFi to connect to your LAN, then wlan0 will be for your LAN connection. If you are using an ethernet adapter, then that should be like eth1 for your LAN connection.

Now issue the following commands:

`sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig`

`sudo nano /etc/dnsmasq.conf`

This will put you into a new file you are creating.  Now copy and paste the following:

`no-resolv`

`server=8.8.8.8       # Use Google DNS`

`interface=eth0       # Use interface eth0`

`no-dhcp-interface=wlan0`

`dhcp-range=eth0,192.168.6.50,192.168.6.100,255.255.255.0,24h # IP range and lease time`

If you using wired LAN, then change the 4th line to:

`no-dhcp-interface=eth1`

Hit Ctrl-X to exit and choose Y and hit enter on the file name that comes up.

Now run this command:

`sudo echo "denyinterfaces eth0" >> /etc/dhcpcd.conf`


