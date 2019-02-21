# Helpful resources
* **Franka Control Interface documentation**: https://frankaemika.github.io/docs/
* **Robot Manual**: accessible from the Desk environment (via browser) at https://172.16.0.2/manual/en on the Workstation computer. The manual is also printed and usually close to the robot.

## Setup
The setup consists of the robot arm (_Po_), the control box (_CB_) and the workstation computer (_W_). As workstation computer, we used a Robotuna.

The connection scheme of the setup is the one presented in the manual of the robot under _Basic set-up_. In short, Po is connected to the CB, the CB is connected to W via Ethernet and W is connected to _the UW network_ through Ethernet. Details about the connections available at https://frankaemika.github.io/docs/getting_started.html.

The W has the necessary software and kernel needed to command the robot via ROS. We followed the guide at https://frankaemika.github.io/docs/installation.html#. The W has one account (name: _hcrlab_, psw: _ask Nick for psw_). You can ssh into the W by `ssh -l hcrlab -X robotuna.cs.washington.edu`.

## TODO
* Better space around the robot: the setup is cluttered and we can barely move around and operate the arm.
* Solve the mystery of the E stop: we don't seem to have a hard E stop and the soft E stop seems different from the one depicted in the Desk interface.