# Vehicle Hacking Setup Guide
Shawn Nicolen

![](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5e/CAN-Bus-frame_in_base_format_without_stuffbits.svg/2000px-CAN-Bus-frame_in_base_format_without_stuffbits.svg.png)
 
Structure of a CAN Frame.
_Source: Daniel Endres via Wikimedia Commons. This image is licensed under the Creative Commons Attribution-Share Alike 3.0 Unported license._

# Introduction
This guide is intended to guide you through the setup of a linux system to communicate with the CAN bus of a vehicle. These can be taken as step by step instructions for someone with little to no experience with vehicle technologies and only a little experience using Linux.

## A Note of Caution
A modern vehicle is a computer attached to a complex and mobile physical system. Misuse of vehicle cybersecurity techniques may create situations which are dangerous to yourself or others. Exercise extreme caution with the techniques described here, and never attempt the steps described while on public roads.

## Special Thanks
Special thank you to Craig Smith (Twitter: @OpenGarages, GitHub: @zombieCraig), the author of the Car Hackers Handbook, for which this guide was intended to serve as supporting material. For more information about this excellent resource visit [http://opengarages.org/handbook/](http://opengarages.org/handbook/). 

## Hardware Requirements
The examples below use the excellent CANTact created by Eric Evenchick (Twitter: @ericevenchick), an open source CAN to USB interface. For more information, visit [http://linklayer.github.io/cantact/](http://linklayer.github.io/cantact/). 

## Linux Requirements
All of the examples herein assume you have a fresh install of Linux and a readily available direct internet connection.
### Ubuntu
The examples given in this document were created with a fresh install of Ubuntu 14.04.4. 
### Mint
Since Mint is based on Ubuntu the examples given below should work without issue.
### Kali
It is possible to use the steps below on Kali Linux but you will need to update your apt-get repositories to be able to use the packages mentioned below. A tool called Katoolin can be used to do so and is available at: [https://github.com/LionSec/katoolin](https://github.com/LionSec/katoolin).

