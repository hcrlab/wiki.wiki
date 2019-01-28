## Documentation

There is [sparse documentation](http://docs.freekuri.com) from Mayfield.

## ROS Environment

Indigo is installed in the usual location, `/opt/ros/indigo`, but you'll want to source the Mayfield install space:

    source /opt/gizmo/setup.bash

## Change Hostname

In addition to configuring `/etc/hostname` and `/etc/hosts`, if you want to interact with the robot's default ROS stack, you'll need to make sure Gizmo knows about the correct hostname when it launches the core. If you don't it'll use the output of the `hostname` command, which won't be reachable on the university network.

Edit `/etc/init/gizmo.conf` and add `export ROS_HOSTNAME=hostname.cs.washington.edu`

## Disable firewall (temporary)

This may be reenabled on reboot

    sudo iptables -F

## Disable firewall (permanent)

Probably don't need to, but all the rules are under

    sudo vi /etc/iptables/rules.v4

Uncomment the "two-way ROS comms" line to open up ROS ports

## Disable default software (gizmo)

    sudo service gizmo stop

To enable it again

   sudo service gizmo start