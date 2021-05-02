## Documentation

There is [sparse documentation](http://docs.freekuri.com) from Mayfield.

## Connect via Serial

Assuming you've either [built a UART-to-USB](https://github.com/KuriRobot/Kuri-Documentation/blob/master/guides/hardware/debug-cable.md) cable or bought a USB UART emulator cable, once they're connected to the motherboard, run screen on your development machine:

    sudo screen /dev/ttyUSB0 115200

## Disable/enable default software (gizmo)

Kuri's default behavior runs as an init script called `gizmo`. In order to develop with the robot, this script must be disabled.

To stop the service until the next reboot

    sudo service gizmo stop

To enable it again

    sudo service gizmo start

To stop the service from running on boot 

    echo manual | sudo tee /etc/init/gizmo.override

Remove the file to reenable.

### Debugging the default software

Logs from the default software are stored in `/var/log/upstart/{SERVICE_NAME}.log`. The startup routine requires multiple pre-requisite services (such as `gizmo-fw`) to fully run before it can start `gizmo`. Therefore, if `/var/log/upstart/gizmo.log` does not explain why the startup software did not launch, look into `/etc/init/gizmo.conf` to see what prior startup services it waits on, and check their logs, and so on. (Note that these log files are **appended** to, so the newest logs will be at the bottom).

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

In addition to configuring `/etc/hostname` and `/etc/hosts`, if you want to interact with the robot's default ROS stack, you'll need to make sure gizmo knows about the correct hostname when it launches the core. If you don't it'll use the output of the `hostname` command, which won't be reachable on the university network.

Edit `/etc/init/gizmo.conf` to add the following lines (after the `rosclean` commands), where you set `gizmo_test_hostname` to your robot's hostname. This command sets the robot's hostname **if** it is reachable, but otherwise does not. This enables the robot to still launch its default software even if it is not connected to wifi.

```
gizmo_test_hostname="panang.hcrlab.cs.washington.edu"
if ping -c 1 -W 1 $gizmo_test_hostname; then
  export ROS_HOSTNAME=$gizmo_test_hostname
fi
```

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

### Troubleshooting Networking

- If even after running `sudo connmanctl scan wifi`, `sudo connmanctl services` still returns nothing, you can use `sudo iwlist wlan0 scan | grep "ESSID"` to run a lower-level wifi scan. After that, `sudo connmanctl services` should list the right services.
- If you do not have connman installed (or cannot install connman) and have network manager installed instead, use `nmcli` to connect to wifi, as documented [here](https://docs.ubuntu.com/core/en/stacks/network/network-manager/docs/configure-wifi-connections). Alternatively, if you have wpa-supplicant installed you should be able to use that to connect to wifi.
- If you have neither connman not network manager installed and cannot install them (this is very rare), you can use a combination of lower-level tools to connect to wifi (this only works for networks with WEP authentication, not WPA). Run `sudo ifconfig -a` to find the name of your wifi device (typically `wlan0`), then run `sudo ifconfig wlan0 up` to turn the wifi device on, then run `sudo iwlist wlan0 scan | grep "ESSID"` to list the names of visible networks, then run `iwconfig wlan0 essid WIFI_NETWORK_HERE key PASSWORD_HERE` with the appropriate name and password to connect to the wifi network, and finally run `sudo dhclient wlan0` to obtain an IP address. See [this thread](https://askubuntu.com/questions/294257/connect-to-wifi-network-through-ubuntu-terminal) for more details.
- There is a known issue pinging and SSH-ing into Kuri when in a networks setup with a wifi extender. It is unclear whether this is due to the Kuri or the network configuration, but in our experience disconnecting the wifi extender has enabled us to ping/ssh into the Kuri.