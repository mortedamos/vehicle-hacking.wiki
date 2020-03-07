# Hardware

There are a wide variety of options for a physical interface to CAN bus.

## CANTact

Most of the examples given in this guide use a device called CANTact, a serial hardware device plugged into our computer via USB. The CANTact is produced by [Eric Evenchick](https://www.evenchick.com/) and can be found at:

https://wiki.linklayer.com/index.php/CANtact

To interface with a vehicle using the CANTact you will also need a DB9 to OBD-II connector, such as the one available at:

https://www.sparkfun.com/products/10087

## BSides Scotland 2019 / Car Hacking Village UK Badge

This hardware, by Ian Tabor [@mintynet](https://github.com/mintynet) and was made available at [BSides Scotland](https://www.bsidesscotland.org.uk/). Since it is Arduino based it presents some interesting opportunities for writing scripts that execute when the device boots.

## Enable CAN Modules in Kernel

You will need to ensure your kernel has the CAN modules enabled. This is done with `modprobe`:

    sudo modprobe can

## CANTact Setup

Make sure the physical PIN out configuration is set correctly on the CANtact. The most common configuration is 3-5-1.

Plug the CANtact device into the computer’s USB port and determine the device name that your CANtact has registered itself as in the linux device directory, _/dev_. We can do this with the `dmesg` command.

    dmesg

The output of this command should look something like this:

![](https://raw.githubusercontent.com/mortedamos/vehicle-hacking/master/img/wiki_dmesg_output.png)
 
_Sample output of dmesg after plugging in the CANtact. The name assigned to this device is highlighted._

Observing the output of the dmesg command I found that my CANtact device was registered as _ttyACM0_. 

You could also follow the results of recent syslog entries to see the name of the device.

    tail -f /var/log/syslog

Next we will create a serial can device link to this device hardware. This can be done as a daemon or directly via interactive session. A daemon is, “a type of program on Unix-like operating systems that runs unobtrusively in the background, rather than under the direct control of a user, waiting to be activated by the occurrence of a specific event or condition.” (http://www.linfo.org/daemon.html)

In the following examples \<CANtact device\> would be replaced with my device name, ttyACM0, the name of the device as we saw in /dev. 

The `slcand` command connects the serial CAN device as a daemon while `slcan_attach` will attach the device directly. The specifics of the command below are detailed in the Car Hackers Handbook, page 39.

`sudo slcand -o -s6 -t hw -S 3000000 /dev/\<CANtact device\>`

Or you can just attach the device directly without using the daemon:

    sudo slcan_attach -o -s6 -w /dev/ttyACM0

Either of these will create a linked serial device named “slcan0” which we will reference in later sections to interface with a physical CAN connection. Much as we set up a virtual CAN device earlier (named vcan0) here we have created an interface to a physical CAN (named slcan0).

Now that we have created a serial link to this new CAN device we need to bring up its network interface.

    sudo ip link set up slcan0

We can check to see that this is set up correctly using the `ifconfig` command.

    sudo ifconfig slcan0

If this returns anything other than an error your device is likely set up correctly.

![](https://raw.githubusercontent.com/mortedamos/vehicle-hacking/master/img/wiki_ifconfig_output.png)

At this point we are ready to plug into the OBDII interface on a target vehicle. 

_Note: Here we will NOT be writing data to the vehicle CAN bus – only reading data. _

The Car Hackers Handbook has an excellent summary of `can-utils` commands on page 41.

* `candump`
   * Dumps the raw packets read from the target bus. It can be used to create log files of CAN traffic for later analysis. 
* `cansniffer`
   * An interactive traffic viewer which will be our main means of watching live CAN traffic. 



![](https://raw.githubusercontent.com/mortedamos/vehicle-hacking/master/img/wiki_cansniffer_output.png)

_Sample output of cansniffer. It works! Recently changed values are highlighted in cansniffer using the “c” option._

## Common Pitfalls

1. Make sure that the pin-out is set correctly on your CANtact. For most American made vehicles the 3-5-1 pin configuration will match the physical pinout configuration of the target vehicle. Other pin configurations may be needed for European or Japanese manufactured vehicles.

![](https://www.obd2allinone.com/graphics/pinout.jpg) 

_Source: [https://www.obd2allinone.com/products/obd2cable.asp](https://www.obd2allinone.com/products/obd2cable.asp)_

2. Make sure that the correct CAN bus baud rate and speed are set. For CAN-H connections you will want to the –s6 option, which corresponds to 500kbps. See page 39 of the Car Hackers Handbook for more information.
3. If you unplug and re-plug the CANtact into the usb port you may need to check /dev for a new device name (usually incremented by 1) and walk through the CANtact set up process all over again using the new device name.
4. When in doubt unplug everything and reboot.
 
## References

1.	http://elinux.org/Bringing_CAN_interface_up
2.	https://discuss.cantact.io/t/has-anyone-gotten-their-cantact-to-work/37
3.	https://discuss.cantact.io/t/using-can-utils/24
4.	https://discuss.cantact.io/t/quick-start-guide/18
5.	http://pinoutsguide.com/CarElectronics/car_obd2_pinout.shtml

