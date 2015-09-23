## Table of Contents
[Overview](#overview)<br />
[Necessary Skills](#skills)<br />
[Stratux Configurations](#configurations)<br />
[Acquiring The Parts](#parts)<br />
[Downloading The Software](#download)<br />
[Loading The Software](#loading)<br />
[- Loading With A Windows PC](#loading-windows)<br />
[- Loading With A Mac](#loading-mac)<br />
[Assembling a Stratux System](#assembly)<br />
[Testing the Stratux](#testing)<br />

<a name="overview"></a>
## Overview

### The Short Version

Stratux is a free software package that allows users to build an ADS-B weather and traffic receiver using cheap, off the shelf hardware. It works with ForeFlight, Avare, Naviator, iFlyGPS, and other EFB and EFIS applications. You can build a Stratux system for about $120 USD.

### The Full Version

Stratux is an open source project to create a low cost, portable, non-certified avionics system that provides single-band (UAT) or dual-band (UAT + 1090ES) ADS-B reception. It also includes optional support for WaaS GPS, and an inertial platform attitude (AHRS). Stratux converts the raw data from the ADS-B receiver(s), GPS and AHRS into industry standard GDL-90 messages and delivers the resulting data over wifi for display on mobile applications and experimental cockpit avionics. As an example, a Stratux system will provide air traffic, weather (including graphic NexRad, Metars, TAFs and winds aloft), and airspace notices (TFRs and SUAs) just like the Apparel Stratus radio. Stratux is based on the popular Raspberry Pi hardware platform, the Linux operating system, and a low-cost software defined radio (SDR) device.

So far, Stratux has been tested on the following platforms:<br />
  -  ForeFlight 7.2 or higher - weather, traffic, AHRS<br />
  -  Naviator - weather, traffic, AHRS<br />
  -  WingX - weather & traffic<br />
  -  Avare<br />
  -  iFly 740 - weather & traffic<br />


<a name="skills"></a>
## Necessary Skills

If you're reasonably computer literate you should have no problem assembling a basic single or dual-band ADS-B receiver. Assembling a Stratux with GPS and/or AHRS is more involved and requires soldering. If in doubt, find some computer-savvy kid at the airport and ask them to help out.

<a name="configurations"></a>
## Stratux Configurations

The Stratux software supports several configurations. These include:

**Single Band ADS-B** - Receives 978 MHz UAT broadcasts from ground-based towers and from aircraft equipped with UAT ADS-B transmitters. This version will give you weather, TFRs, and rebroadcast traffic if your airplane or another airplane in the area has ADS-B Out. At the moment, the ground based towers which rebroadcast aircraft traffic only do so to small regions or "hockey pucks" surrounding aircraft equipped with ADS-B out. By January 2016, the FAA will begin rebroadcasting all traffic targets including ground-based radar targets from UAT towers even when there are no ADS-B out equipped aircraft in the vicinity.  There are UAT towers all across the country (USA only) and coverage across CONUS is nearly complete.

**Dual Band ADS-B** - Receives both 978 MHz UAT and 1090 ES broadcasts. 1090 ES will detect some additional traffic - mostly airliners with Mode ES transponders. Building a dual-band unit requires an extra radio tuner module that costs roughly $22.

**Single or Dual Band ADS-B + GPS + AHRS** - Either the single or the dual version can be enhanced with a combination GPS and attitude sensor. GPS provides location, GPS altitude, ground speed, and ground track. The AHRS sensor provides pitch and roll information that can be used to drive an attitude display and barometric pressure readings that can be used for backup altitude. Building a GPS + AHRS system requires an additional component that costs $40 - $50.

<a name="parts"></a>
## Acquiring The Parts

While it is possible to assemble a Stratux system using other components, this tutorial includes the parts list for the standard system. This helps to insure compatibility and simplifies the process of supporting users.

### Single Band (UAT Only) Stratux

If your primary goal is weather, TFRs, and rebroadcast traffic, you can probably get by with a single-band tuner. Here’s the shopping list. All links point to Amazon but you can find the parts at other online resellers.

1. [Raspberry Pi 2 Starter Kit](http://amzn.com/B00MV6TAJI) - $69.99
1. [NooElec R820T2 USB Radio Tuner](http://amzn.com/B00P2UOU72) (aka “SDR Dongle) - $21.95
1. [Kmashi USB Battery Pack](http://amzn.com/B00JM59JPG) - $13.99
1. [Sticky-Back Velcro](http://amzn.com/B000TGSPV6) - $3.97

(Total price: $109.90 - shipping may be extra depending on the options you select and whether or not you subscribe to Amazon Prime.)

The starter kit contains the Raspberry Pi computer, a USB Wifi adapter, a small case for the computer, heatsinks for the chips, an HDMI cable, and a power supply. If you choose to source the parts of the Starter Kit separately, be sure to get a “Raspberry Pi 2 B”, and not an older model. Stratux will not work on any of the older models of Pi.

The Stratux software expects the exact chipset found in the Edimax EW-7811Un. If you chose another Wifi adapter make sure that it uses the Realtek 8188CUS chipset. If you buy the Starter Kit, you don’t have to worry about this.

The battery pack is required if you want the unit to be completely portable. If you will be powering your Stratux off of ship’s power using a 12v-to-USB (or 24v-to-USB) adapter, you can skip it. Be aware that Stratux draws a good bit of current, so be sure whatever battery pack and / or cigarette lighter USB adapter you pick can provide at least 2.1 amps at 5 volts into a microUSB plug.

### Dual Band (UAT + 1090ES)

Dual band adds the ability to simultaneously listen for traffic data from aircraft outfitted with 1090 Extended Squitter (ES) transponders - mostly airliners today, but that will change to include many IFR-capable aircraft that fly above 18,000 feet as the 2020 mandate draws close.

Going dual-band is very easy: just buy another NooElec R820T2 SDR tuner. Stratux will use the first tuner for UAT and the second for 1090ES. This pushes the total price for your Stratux up to $131.85.

To connect both SDR tuners at the same time you will need USB extension cables as the devices are too large to fit side-by-side or top/bottom in the Pi’s USB ports. (You can make them fit by removing the plastic housings but then you will need a custom case.) To give yourself the most flexibility you might want to go with a “right-angle” and a “left-angle” extender, though a pair of straight extensions will also work. With these, your total cost is $145.83.

### GPS and AHRS

If you want your Stratux to provide GPS location and backup attitude data, you can add on a module that includes all of the necessary sensors in one package. The module is called the RY835AI and is made by a Taiwanese company called Reyax <http://www.reyax.com/Module/GPS/RY835AI/RY835AI.pdf>. Currently, the only source for this module is on eBay. If that link is invalid, simply search eBay for “RY835AI”.

As of this time, the module costs $40 plus $6 shipping from Taiwan. Shipping typically takes 10 - 14 days.

Be aware that connecting the RY835AI involves configuration of the module using a Windows application, and soldering 22 ga wires from the module to the GPIO pins on the Raspberry Pi. It is not difficult or complicated if you have some electronics experience, but it is not recommended for beginners who have never handled a small soldering iron.

Note that you can add the GPS / AHRS module to either a single-band or dual-band Stratux system. Dual band is not a requirement for GPS / AHRS.

###Cases

There are a number of custom enclosures (cases) for the Stratux system (computer board, GPS/AHRS module, SDR modules, antennae and connecting cables) that make for a more compact installation. At this point none of them are available “off the shelf”. If you want one, you will need to either print it yourself using a 3D printer, or use one of several 3D printing services to fabricate it for you. Other users have repurposed enclosures from old electronics.

<a name="download"></a>
## Downloading The Stratux Software

You can download the latest version of the Stratux software from here (GitHub). The page lists multiple releases of the software, so you will want to find the latest stable release. Stable releases are tagged with a green flag that says “Latest Release”. 


Do not download from any of the “Pre-Release” versions listed. These are still undergoing testing and may not be stable. (Or do - we always need beta testers.)

Download the zipped (compressed) system image file, not the source code. In the above screenshot, the image file is “stratux-v0.3b2-5a568e27ce-09162015.img.zip” and weighs in at 282 megabytes.

Once the file is downloaded, you will need to decompress it. THE UNCOMPRESSED IMAGE IS LARGE - NEARLY 3.3 GIGABYTES. BE SURE YOU HAVE ENOUGH ROOM ON YOUR DRIVE BEFORE YOU UNCOMPRESS IT.

After the decompression completes you should see a file with the same filename as the compressed copy you downloaded, but without the .zip extension at the end. This is the system image that you will load onto the SD card in the next step.

<a name="loading"></a>
## Loading The MicroSD Card for the Raspberry Pi

The MicroSD card is like a tiny hard drive that contains the operating system and the Stratux software. As you saw, the system image is 3.3 GB, so you will need a MicroSD card with at least that much space. (The card included with the Starter Kit is 8 GB - plenty of space for Stratux.)

The next step is to copy the system image onto the MicroSD card. The process you use for this depends on what type of computer you use.

<a name="loading-windows"></a>
### Loading The MicroSD Card From A Windows Computer

Start Here: <https://www.raspberrypi.org/documentation/installation/installing-images/windows.md>

<a name="loading-mac"></a>
### Loading The MicroSD Card From A Mac

There are several ways to load the SD card from a Mac. This tutorial uses the Terminal method because this doesn’t require any additional software. You can find information on other approaches here.

To copy the Stratux image to the MicroSD card, insert the card in the SD card adapter and insert that in your Mac’s SD card slot. You should see a new disk drive appear in Finder.

Next, open the Terminal application. In Finder, select “Applications” then scroll down to find the “Utilities” folder. Launch the Terminal app by double-clicking.

In terminal, use the following command to change directories to your downloads directory

    cd ~/Downloads/

(Press enter after you type the command.)

You should now be able to find the Stratux image file in the Downloads directory by typing the following:

    ls -tr

This lists files from oldest to newest. The Stratux image file should appear at the bottom of that list. It will look something like:

    stratux-v0.3b3-c3e6d41ebe-09192015.img

This is the full name of the image file. If you don’t see something that starts with “stratux-” and ends with “.img” then you’re going to need to find the file. Perhaps you downloaded it to some other directory?

Next you need to find the disk identifier for the MicroSD card. To do this, type the following into the Terminal app:

    diskutil list

This should result in a list of disk devices connected to your Mac. Here’s an example:

    Stevens-MacBook-Pro-2:Downloads ssokol$ diskutil list
    /dev/disk0
       #:                       TYPE NAME                    SIZE       IDENTIFIER
       0:      GUID_partition_scheme                        *256.1 GB   disk0
       1:                        EFI EFI                     209.7 MB   disk0s1
       2:          Apple_CoreStorage                         255.2 GB   disk0s2
       3:                 Apple_Boot Recovery HD             650.1 MB   disk0s5
    /dev/disk1
       #:                       TYPE NAME                    SIZE       IDENTIFIER
       0:                  Apple_HFS MacintoshHD            *254.8 GB   disk1
                                     Logical Volume on disk0s2
                                     38EA84EF-F538-490C-A3B0-B77663C8630C
                                     Unlocked Encrypted
    /dev/disk2
       #:                       TYPE NAME                    SIZE       IDENTIFIER
       0:     FDisk_partition_scheme                        *15.9 GB    disk2
       1:             Windows_FAT_32 boot                    58.7 MB    disk2s1
       2:                      Linux                         15.9 GB    disk2s2
    Stevens-MacBook-Pro-2:Downloads ssokol$ 

Note that this shows three different disks:

“/dev/disk0” which is the recovery disk that Mac OS X creates. 
“/dev/disk1” is the main hard drive for the computer - it has only one large Apple_HFS partition. 
“/dev/disk2” is the MicroSD card.

Beware: the number assigned to the MicroSD card varies depending on what’s attached to your computer. On a modern Mac it will not be /dev/disk0 or /dev/disk1 as these are always used by the main drive. If you have a backup drive attached or if you have any .dmg files loaded, they will appear here. Look for a disk with an entry for “Windows_FAT_32” - that is most likely your MicroSD card.

Once you know the disk number, the next step is easy. In the terminal, type the following, using the disk number for your MicroSD card:

    diskutil unmountDisk /dev/disk2

BE SURE TO REPLACE “disk2” WITH THE DISK NUMBER FOR YOUR MicroSD CARD!

The system should respond with something like:

    Unmount of all volumes on disk2 was successful
 
Now you’re free to write the image file to your MicroSD card. The image should be written to the “raw” disk device - this is just like the disk number value but with an “r” in front of it. For example, if your MicroSD card is “/dev/disk2” your raw disk device value will be “/dev/rdisk2”

To begin the copy process, type the following in Terminal:

    sudo dd bs=1m if=[Stratux Image] of=[raw disk device]

BE SURE TO REPLACE “[Stratux Image]” with the name of the Stratux image file you have (see above) AND REPLACE “[raw disk device]” WITH THE CORRECT DISK NUMBER. NOTE THE “r” IN FRONT OF “disk”.

You will be prompted to enter your password. Do so. When you do, you’ll see the Terminal app appear to do nothing. This is normal - the data is being copied to your MicroSD card. It takes a while - up to 15 minutes. When it is done the Terminal will display some information about the amount of data copied and return you to the $ prompt. Should look a lot like:

    3125+0 records in
    3125+0 records out
    3276800000 bytes transferred in 380.866025 secs (8603550 bytes/sec)
    Stevens-MacBook-Pro-2:Downloads ssokol$

The last step is to eject the newly loaded MicroSD card. To do so, type:

    sudo diskutil eject /dev/rdisk2

You may need to enter your password again. After you’ve done this, you can pull the SD adapter out of the SD slot. Your MicroSD card is loaded and ready to run.

<a name="assembly"></a>
## Assembling Stratux

At this point we will assume you have the computer in the case that came with the Starter Kit, but no system case and are just assembling the Stratux to test it on a bench top.<br />
1) Insert the MicroSD card into the raspberry pi slot for it. It is on the bottom of the circuit board on the far side from the USB connectors. The card is inserted with the gold connector stripes facing up to the computer board.

2) plug in the USB wifi module

3) plug in one or both USB SDR modules. To get all the USB modules to fit on the computer ports, it may be necessary to remove the plastic cases (extremely carefully!!). Alternatively, you may use an unpowered USB hub accessory to plug the modules into, and the accessory then plugs into the computer.

4) plug the power cord (USB to microUSB) into the wall power adapter and the computer board.  The two small LEDs on the circuit board will twinkle for a few moments then go out. If there are LEDs on the SDR modules, they will stay on.

<a name="testing"></a>
## Testing Stratux

Place the system somewhere with a clear view of the sky and power up.  Have the antenna(s) aligned vertically. Start up on the Stratux will take about 15 seconds while the device sets up its local WiFi network and initializes its radio receiver(s). Stratux software default settings create a WiFi network named "Stratux" with a web page control panel at <http://192.168.10.1>. See the **Options & Enhancements** section to change these if desired. Using a web browser on another device, open that web page. If you see it, Stratux is running. If there is air traffic or a UAT tower nearby, the message counts in the left column will begin to count up. The CPU temperature should start off just above ambient and climb to quite warm, but should remain below 160F.

Stratux keeps log files of what it is up to and what ADS-B messages it receives. These are mostly used to debugging, but are easily examined by browsing to <http://192.168.10.1/logs/>. There you will find several Stratux log files as well as a number of Raspberry Pi system logs.

if the Stratux web interface does not show up at 192.168.10.1, you can try opening a terminal session to that address to see if the Raspberry Pi is awake and healthy. To run a terminal session, you need a software on your mobile device or computer which handles "SSH" or secure shell sessions which is basically a remote login capability of Unix systems like the Raspberry Pi.  The default login and passwords for the Raspberry Pi are pi/raspberry.

## Using Stratux

## Adding GPS and AHRS

## Options And Enhancements#

###Antennas

###Changing the WiFi Network settings




## Glossary

1090ES

ADS-B

GDL-90

GPIO

MicroSD Card

Raspberry Pi

Ryax RY835AI

SDR 

UAT

Wifi 