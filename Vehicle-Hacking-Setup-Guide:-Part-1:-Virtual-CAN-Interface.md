# Virtual CAN Interface Setup

Linux has had support for CAN bus since [April of 2008](https://kernelnewbies.org/Linux_2_6_25#Controller_area_network_.28CAN.29_protocol_support), including support for a virtual interface that makes it easy to learn the basics. With a few steps support for CAN can be enabled in your environment.

## Install can-utils

    sudo apt-get update
    sudo apt-get install can-utils

## Load Kernel Modules

You will need to ensure your kernel has the CAN modules enabled. This is done with the `modprobe` command.

For physical CAN devices:

    sudo modprobe can

For virtual CAN devices:

    sudo modprobe vcan

Note that if CAN modules are successfully installed you may not see any output from these commands. No output from the commands also means no errors, so you are good to proceed.

## Add and Test Virtual CAN Device

Add the virtual CAN device and enable it with the following commands:

    sudo ip link add dev vcan0 type vcan
    sudo ip link set up vcan0

At this point the virtual CAN device should be up and running. Let’s test it…

Open two terminal windows. The first window will watch for CAN traffic. In terminal window 1 type:

    candump vcan0

The second terminal window will send traffic, which will be displayed by the first window. In terminal window 2 type:

    cansend vcan0 123#DEADBEEF

If everything is set up correctly you should see the CAN frame from terminal window 2 arrive in terminal window 1.

To generate continuous stream of random CAN traffic, type the following in terminal 2:

    cangen vcan0

You should see a stream of random CAN data arrive in terminal 1. To stop sending random CAN traffic from this terminal hit Control C to terminate the program.

### Note of Caution

I don’t recommend running the `cangen` command against a real vehicle during later exercises, as there is no telling what the random traffic this command generates will do to the target vehicle.

## Further Study

The Car Hackers Handbook by Craig Smith (@zombieCraig) has an excellent summary of `can-utils` commands on page 41. Give a few of them a try. Observe the traffic you send and receive. Try creating a log file of some sample CAN commands by writing commands to standard output.  

     candump vcan0 > candumpoutput.txt

Familiarize yourself with `can-utils`. It is much safer and easier to do this with a virtual device than an actual physical vehicle.
