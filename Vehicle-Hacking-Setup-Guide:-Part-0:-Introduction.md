# Vehicle Hacking Setup Guide

![](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5e/CAN-Bus-frame_in_base_format_without_stuffbits.svg/2000px-CAN-Bus-frame_in_base_format_without_stuffbits.svg.png)
 
Structure of a CAN Frame.
_Source: Daniel Endres via Wikimedia Commons. This image is licensed under the Creative Commons Attribution-Share Alike 3.0 Unported license._

# Introduction
This guide is intended to guide you through the setup of a Linux system to communicate with the network inside a modern vehicle. It can be taken as step by step instructions for someone with little to no experience with vehicle technologies and only a little experience using Linux. The goal is to got from a fresh install of a Linux operating system to some basic vehicle hacking and information gathering.

## A Note of Caution
A modern vehicle is a computer attached to a complex and mobile physical system. Misuse of vehicle cyber security techniques may create situations which are dangerous to yourself or others. Exercise extreme caution with the techniques described here, and never attempt the steps described while on public roads.

## Requirements

### Reading

#### Car Hackers Handbook by Craig Smith
The 2016 edition of the Car Hackers Handbook by Craig Smith (Twitter: @OpenGarages, GitHub: @zombieCraig) is an excellent resource for which this guide was intended to serve as supporting material. The Car Hackers Handbook is available for free at [http://opengarages.org/handbook/](http://opengarages.org/handbook/). 

#### CAN Bus 
Controller Area Network (CAN) is the standard used in most modern vehicles that allows its various electronic components to communicate with each other. More information can be found at the following:

1. https://en.wikipedia.org/wiki/CAN_bus
2. https://elinux.org/CAN_Bus

### Hardware
The examples in this guide use the excellent CANTact created by Eric Evenchick (Twitter: [@ericevenchick](https://twitter.com/ericevenchick)), an open source CAN to USB interface. For more information, visit [http://linklayer.github.io/cantact/](http://linklayer.github.io/cantact/) or [https://github.com/linklayer](https://github.com/linklayer). 

### Software
All of the examples herein assume you have a fresh install of Linux and a readily available direct internet connection.
#### Ubuntu
The examples given in this document were created with a fresh install of Ubuntu 14.04.4. 
#### Raspbian
The portability and small form factor of Raspberry Pi makes it an appealing choice for vehicle hacking. The instructions given in these documents are verified to work on Raspbian 9. 
#### Mint
Since Mint is based on Ubuntu the examples given here have been tested and should work without issue.
#### Kali
It is possible to use the steps in this guide with Kali Linux but you will need to update your apt-get repositories to be able to use the packages mentioned here. A tool called Katoolin can be used to do so and is available at: [https://github.com/LionSec/katoolin](https://github.com/LionSec/katoolin).

