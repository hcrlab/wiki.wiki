## Documentation

There is [sparse documentation](http://docs.freekuri.com) from Mayfield.

## Disable/enable default software (gizmo)

Kuri's default behavior runs as an init script called `gizmo`. In order to develop with the robot, this script must be disabled.

To stop the service until the next reboot

    sudo service gizmo stop

To enable it again

    sudo service gizmo start

To stop the service from running on boot 

    echo manual | sudo tee /etc/init/gizmo.override

Remove the file to reenable.

## ROS Environment

Indigo is installed in the usual location, `/opt/ros/indigo`, but you'll want to source the Mayfield install space:

    source /opt/gizmo/setup.bash

## Building a workspace

Kuri's default build system is `catkin_make`.

In order to link against the built-in packages, your workspace needs to overlay `/opt/gizmo`. This process is described in
the second part of [this tutorial](http://wiki.ros.org/catkin/Tutorials/workspace_overlaying).

catkin_make advice

* It can be difficult to force a particular package to not be built in a workspace. If blacklisting and `CATKIN_IGNORE` files fail you, it may be because there are lingering binaries under `devel/share/<package>`. Just delete them. If all else fails, you can remove the package from the workspace, then remove the `build` and `devel` folders and rebuild.

## File Transfer

Kuri doesn't have apt sources configured, and it generally would not be wise to mess with the package configuration. You won't be able to install comfortable tooling (unless you want to do it from source), so you may want to develop on another machine and copy files to the robot as needed.

Use [`rsync`](https://linux.die.net/man/1/rsync) for this.

    rsync -havz ~/catkin_ws/src username@panang.hcrlab.cs.washington.edu:catkin_ws/src   

## Running ROS Code on the Robot

* Ensure that the default software is stopped (disable gizmo with the instructions below).
* Make sure the firewall is open for ROS ports
* Make sure you've exported a reasonable value for `ROS_HOSTNAME` in every on-robot shell you'll be using
````
export ROS_HOSTNAME=panang.hcrlab.cs.washington.edu
````

And remember to point any external computer's `ROS_MASTER_URI` at the robot's hostname.

    export ROS_MASTER_URI=http://panang.hcrlab.cs.washington.edu:11311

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

## Installing Additional Packages

You will likely want to install convenience software like `tmux`. However, the Kuri has an empty `/etc/apt/sources.list` file, and therefore does not know where to look to install standard packages. To solve this, copy the text from [here](https://gist.github.com/justbuchanan/d045498c95fa1cd2dc70) to `/etc/apt/sources.list`, and then run `sudo apt-get update`. You should now be able to install standard packages available on Ubuntu 14.04.

To install catkin tools in order to use `catkin build` instead of `catkin_make`, run `sudo pip install -U catkin_tools`.

## Configure networking

Kuri uses connman (as opposed to something like Network Manager). The primary user interface is [`connmanctl`](https://www.mankier.com/1/connmanctl). The Arch [guide to connman](https://wiki.archlinux.org/index.php/ConnMan) is helpful.

### Add network

    sudo connmanctl scan wifi
    sudo connmanctl services
    sudo connmanctl connect <connman ID of desired network>

### Remove network
First try:

    sudo connmanctl config <connman ID of desired network> --remove

If that doesn't work, then do:

    sudo connmanctl config <connman ID of desired network> --autoconnect no

If even that doesn't work, you have to manually delete the config files for the networks. Go into the connman config directory, and remove the appropriate files. Note that the connman ID here will be a substring of the full connman ID.

    cd /var/lib/connman/
    sudo rm -r <sub-connman ID>.config
