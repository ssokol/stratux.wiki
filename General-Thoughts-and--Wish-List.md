# Read-Only Filesystem

I've been down the path of trying to create a clever switching process to cleanly shut down the Pi and to be honest, it's a huge pain. The ultimate goal would be to have the system run off of a managed battery and shut down when the last client disconnects. This requires a battery, battery control hardware, charging hardware, etc. In reality, 99% of these will be powered either off of a USB battery pack or from a 12v converter connected to ship's power. There's no good way to interface with the USB battery pack or with the 12v converter, so we're better off just assuming that in production use, most of these will be disconnected (from the battery pack) or turned off (at the plane's master switch).

The more logical path - at least in the short term - is to harden the filesystem by converting it over to read-only. This poses a few potential issues:

1. Where do you store weather data for offline use?
1. Where do you store log files for debugging?
1. Where do you store configuration items (/etc/stratux.conf)?

Some of these items can be handled using a ramdisk / in-memory FS. We need to do some memory profiling to see how much free space is available when the system is running. It might work out that we can dedicate 100mb to for logs, which will probably solve just about every normal case.

The other option is to add a USB drive as a R/W filesystem. Perhaps the best way to use this is to only mount it when necessary, write to it, and quickly unmount it. That reduces the chance of it being corrupted by a shutdown.

# Modular Data Sources

While it is quite convenient to have the data sources incorporated into a single executable, it is a bit dangerous. It would be better to separate concerns into their own applications, all of which feed to / through the main gen_gdl90 application to the client(s). This avoids the scenario where a fault in one module / component brings down the entire application. Here's a quick / dirty diagram:

![NG Architecture](https://www.stevensokol.com/stratux/stratus_ng_architecture.png)


# Admin Interface

## Network

I'm not sure how practical it is, but I really would like to see a way for the device to operate as either an access point or as a client to an existing wireless or wired network.

* Edit the SSID
* Place the wifi interface in client mode
* Configure the eth0 Ethernet interface (DHCP / static)
* Enable / disable DHCP server
* Change the DHCP range
* Display a detailed list of connected clients
* Ping a client device

## ADS-B

* Enable / disable 978 MHz UAT
* Enable / disable 1090 MHz ES
* Enable / disable traffic

## GPS

Perhaps not strictly necessary, but it would be nice if the system allowed you to assign a primary and a backup GPS device. For each device we need to be able to select:

* Enable / disable
* Serial port
* Baud rate
* GPS protocol (NMEA or uBlox)

## AHRS

* Enable / disable
* Calibrate magnetometer
* Tare (set as level)
* Manually adjust roll, pitch, yaw offsets

## Altitude / Baro

## Logging

## Debugging

It would be great if there was a way for a debug console to subscribe live to message flow on either side of the gen_gdl90 application, allowing developers to view incoming raw messages from the radios, GPSs, AHRSs, etc. and to also see the GDL-90 messages being generated on the "far" side.

It would also be useful to be able to record messages (again, on either side), edit them, and play them back - either replacing the message flow from the sensor decoder module or replacing the real-time GDL-90 message flow with the capture.