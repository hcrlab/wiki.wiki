## Helpful Links

* [KuriRobot GitHub Org](https://github.com/kurirobot)
* [MayfieldRobotics Public GitHub Org](https://github.com/MayfieldRoboticsPublic)

## Helpful Filesystem Locations

* `/etc/init/mayfield-data.conf`: mount microSD card to /mayfield/data and symlink `~/.gizmo` to `/mayfield/data/user`. Copies WiFi configurations over to `/var/lib/connman`, jiggles Bluetooth MAC address, reset the Geosemi camera

* `/etc/init/gizmo-gpio.conf`: configure GPIO pins for audio, LEDs, head control

* `/etc/init/gizmo.conf`: Starts gizmo, which in turn builds and runs the launch configuration for the robot's ROS components. Sets up ROS env variables before running `gizmo`

  - You can `sudo service gizmo stop|start` if you want to run a launch manually 

* `/opt/gizmo`: The build space for most of Mayfield's ROS software

* `/mayfield/data/.ros/log/`: typical ROS logging directory

* `/var/log/syslog`: Most system messages, including some from ROS nodes

* `/opt/gizmo/lib/python2.7/dist-packages/app_bringup`: Gizmo entrypoint