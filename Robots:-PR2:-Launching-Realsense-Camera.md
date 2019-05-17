# Launching PR2's Realsense Camera

PR2's realsense runs on a computer called `c3`. There are two ways to connect to `c3` and launch the realsense depending on your use case. If you want to visualize/get the data from the realsense on your local machine follow the instructions beginning from the section below, otherwise skip to the [Connecting to `c3` via WiFi](#connecting-to-c3-via-wifi) section.

Make sure the robot is turned on. Follow the instructions in the [Starting the robot](https://github.com/hcrlab/wiki/wiki/Robots:-PR2:-Usage-Guide#starting-the-robot) section of the usage guide to turn on PR2. 

## Prerequisites for Visualizing Realsense Data 

If you want to visualize the data from the realsense camera on your personal machine you have to connect your machine to PR2's router via ethernet. Remove PR2's back cover; there will be bolts on either side of the head you must unscrew before pulling the back cover off. Once the back cover is removed you will see the router. Connect one end of the ethernet cable to the router and the other end to your local machine. 

<p align="center">
<img src="https://raw.githubusercontent.com/hcrlab/wiki/master/pr2/img/pr2_back_cover.jpg" width="25%" height="25%" />
<img src="https://raw.githubusercontent.com/hcrlab/wiki/master/pr2/img/pr2_back_cover_bolt.jpg" width="25%" height="25%" />
<img src="https://raw.githubusercontent.com/hcrlab/wiki/master/pr2/img/pr2_ethernet.jpg" width="25%" height="25%" />
</p>

Next you have to change the `IPv4 Settings` of your wired connection so that you can communicate with `c1` (PR2's main computer) and `c3` (the computer running the realsense). Click on the WiFi/Ethernet icon, then press `Edit Connections`. Select your wired connection, press `Edit`, click the `IPv4 Settings` tab and set the address/network/gateway to the same numbers in the image below.

<p align="center">
<img src="https://raw.githubusercontent.com/hcrlab/wiki/master/pr2/img/pr2_c3_network_settings.png" width="50%" height="50%" />
<img src="https://raw.githubusercontent.com/hcrlab/wiki/master/pr2/img/pr2_ipv4_settings.jpg" width="34.5%" height="34.5%" />
</p>

Turn the robot on and make sure you can ping `c1` and `c3`:

```shell
$ ping 10.68.0.1 # c1
$ ping 10.68.0.128 #c3
```

If you are unable to ping `c1` or `c3` trying turning off your WiFi.

Next ssh in c1:

```shell
$ ssh <USER>@10.68.0.1 # Use the same user account you would use when ssh-ing into rosie.hcrlab.cs.washington.edu
$ robot claim
$ setrobot c3 # sets ROS_IP to 10.68.0.1 so that your local machine and c3 can use c1's master roscore while you are tethered to the robot
```

Then follow the instructions in the instructions in the [Starting PR2 software and calibrating the joints](https://github.com/hcrlab/wiki/wiki/Robots:-PR2:-Usage-Guide#starting-pr2-software-and-calibrating-the-joints) section of the usage guide. It is important that you have run `setrobot c3` before running `robot start` so that the master `roscore` uses the correct `ROS_IP`. If you started the robot before typing `setrobot c3`, stop the robot with `robot stop`, run `setrobot c3` and start the robot again.

Now ssh into `c3` and then skip to the [Launching Realsense](#launching-realsense) section:
```shell
$ ssh c3@10.68.0.128 # See private wiki for password
```

## Connecting to `c3` via WiFi

First follow the instructions in the first 3 sections of the [Usage Guide](https://github.com/hcrlab/wiki/wiki/Robots:-PR2:-Usage-Guide).

In order to connect to `c3` you first have to ssh into `c1`. Run the following commands:

```shell
$ ping rosie.hcrlab.cs.washington.edu # Make sure you can ping c1 before ssh-ing
$ ssh <USER>@rosie.hcrlab.cs.washington.edu # ssh-ing into c1
$ ping c3 # You should be able to ping c3 from c1
$ ssh c3@c3 # See private wiki for password
```

## Launching Realsense

If you want depth registered point cloud in addition to rgb images, run the following command in `c3`:

```shell
roslaunch realsense2_camera rs_rgbd.launch camera:=realsense enable_pointcloud:=true
```

Otherwise run:

```shell
roslaunch realsense2_camera rs_camera.launch camera:=realsense enable_pointcloud:=true
```

If you do not want point cloud data, remove `enable_pointcloud:=true` from the command

## Visualizing Realsense Data

If you followed the instructions in the [Prerequisites for Visualizing Realsense Data](#prerequisites-for-visualizing-realsense-data) and the [Launching Realsense](#launching-realsense) sections respectively you can now visualize the realsense data in Rviz!

First make sure you are using the [Recommended `.bashrc`](https://github.com/hcrlab/wiki/wiki/Development-Environment:-Recommended-bashrc#desktop-bashrc) on your local machine. 

Then run `setrobot c3` to set the `ROS_MASTER_URI` that of `c1`. Open Rviz and set the fixed frame to `base_link`. You can now add and visualize the realsense ros topics!