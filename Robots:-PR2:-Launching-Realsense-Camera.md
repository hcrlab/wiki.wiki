# Launching PR2's Realsense Camera

PR2's realsense runs on a computer called `c3`. There are two ways to connect to `c3` and launch the realsense depending on your use case. If you want to visualize/get the data from the realsense on your local machine follow the instructions beginning from the section below, otherwise skip to the [Launching Realsense](#launching-realsense) section.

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

Now make sure you can ping `c1` and `c3` and ssh into each computer:

```shell
$ ping 10.68.0.1 # c1
$ ping 10.68.0.128 #c3
$ ssh <USER>@10.68.0.1 # use the same user account you would use when ssh-ing into rosie.hcrlab.cs.washington.edu
$ ssh c3@10.68.0.128 # see private wiki for password
```

## Launching Realsense