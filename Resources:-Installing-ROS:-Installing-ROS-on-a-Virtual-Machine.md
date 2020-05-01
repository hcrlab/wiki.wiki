### Setting up a VM

Download a ubuntu iso and use it to create a VM in vmware. After logging in for the first time, you may or may not have an internet connection (for me, I had internet after the first log-in but not subsequent log-ins).

If you don't have connection in your VM, check:

https://communities.vmware.com/thread/616964
https://superuser.com/questions/214888/how-to-connect-to-internet-from-ubuntu-which-is-installed-in-a-virtual-machine-u

Setting your network type to either Bridged or NAT in your VM's network settings (accessed through vmware) may work for you (bridged works for me).

### ROS

Install the latest version of ROS compatible with your ubuntu release:
http://wiki.ros.org/melodic/Installation/Ubuntu

The installation process is mostly painless if you follow the listed steps. You can install additional ROS packages in the standard way:
If you're using Melodic, to install a base package of a certain name, generally the command is:

```bash
sudo apt install ros-melodic-*package_name*
```

### Using ROS
If everything worked as expected, you should now be able to use ROS to communicate with robots. Note that if you are using a multi-computer ROS setup, ROS_IP on your remote computer should point to the IP address of the VM, not of the host machine.