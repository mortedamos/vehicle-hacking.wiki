# Applications Setup

## SocketcanD

Socketcand is a linux daemon that provides access to CAN interfaces on a machine via a network interface.  It is required by other applications listed later in this guide.

In order to compile SocketcanD you may need to install some development packages: 

    sudo apt-get install libconfig-dev 
    sudo apt-get install libreadline6-dev 
    sudo apt-get install libssl-dev
    sudo apt-get install autoconf

And, in order to download SocketcanD you will need to install git:

    sudo apt-get install git

Obtain the source code for SocketcanD using git:

    git clone http://github.com/dschanoeh/socketcand.git

Now, compile it...

    cd socketcand
    autoconf
    ./configure
    make clean
    make
    sudo make install

Lets try attaching socketcand to a CAN interface. For this, let's use a virtual can interface from one of our earlier examples: vcan0. Remember to set up your virtual CAN interface before trying this next command.

    socketcand -v -i vcan0

### References

1. https://github.com/dschanoeh/socketcand

## Kayak

Kayak is a free  application for CAN bus diagnosis and monitoring by Jan-Niklas Meier. You can either use git to obtain the files and compile it yourself or download the binary. For either, see:

[http://kayak.2codeornot2code.org/](http://kayak.2codeornot2code.org/)

### Installing Kayak From Source (Git)

Run the following to obtain Kayak using git:

    git clone git://github.com/dschanoeh/Kayak

Then to build it you will need Apache Maven, a build manager for java projects:

    sudo apt-get install maven

Finally, you can build the project:

    cd Kayak
    mvn clean package

To run Kayak you can find the executable in: 

    Kayak/application/target/kayal/bin/kayak

### Install Kayak From Binary

Go to the [Kayak website](http://kayak.2codeornot2code.org/) to download the binary installer, then run it.

### Running Kayak

Before running Kayak make sure that SocketCanD is running and attached to a live CAN interface, either virtual or real. In the examples below we will use a virtual interface for testing purpose. If you are following along make sure you have created the virtual CAN interface per earlier instruction.

    socketcand -i vcan0

### References

1. Kayak Tutorial: http://kayak.2codeornot2code.org/tutorial.html
2. http://kayak.2codeornot2code.org/

## ICSIM

ICSIM is a fun application written by Craig Smith (@zombieCraig) that allowed you to use the keyboard or joytstick to generate simulated CAN traffic. 

### Joystick Setup

If you want to use a joystick you will need to add joystick support.

    sudo apt-get install joystick

Jstest-gtk is a program that can be used to calibrate the joystick

   sudo apt-get install jstest-gtk

### Installing ICSIM

ICSim will require a few libraries to run:

    sudo apt-get install libsdl2-dev 
    sudo apt-get install libsdl2-image-dev 
    sudo apt-get install can-utils

Download ICSim and compile it from its github site:

[https://github.com/zombieCraig/ICSim](https://github.com/zombieCraig/ICSim)

You can run the following commands to setup a virtual can interface:

    sudo modprobe can
    sudo modprobe vcan
    sudo ip link add dev vcan0 type vcan
    sudo ip link set up vcan0

You can now use icsim to simulate can traffic to the virtual interface:

    icsim vcan0

## References

1. ICSIM: https://github.com/zombieCraig/ICSim
