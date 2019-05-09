Usage guide for the PR2
===

Starting the robot
---
1. Open a terminal and ssh into the robot: `ssh USER@rosie.hcrlab.cs.washington.edu`
2. Before using the robot you need to "claim" it so that other people aren't using it simultaneously. Enter the command `robot claim` to do this. If someone else is listed as using the robot, you can steal the robot from them as long as they have stopped using it. 
3. Press the `start` button on the wireless run-stop and make sure the run-stop button on PR2's back is popped out. (To pop out button, twist to the right and let go)
4. You can now run `robot start` to start the processes that are prerequisites for moving and sensing. **Make sure there is ample room around PR2 for its calibration dance**.
    * Wait 1-2 minutes for PR2 to begin its calibration dance. If it does not start calibrating after 2 minutes, push the run-stop button on PR2's back and then pop it out.
    * If PR2 still is not calibrating, then follow step 5 and run `rosrun rqt_pr2_dashboard rqt_pr2_dashboard`. A separate dashboard window will appear. The dashboard has a gear icon at the top. Click on it and select "Reset Motors" from the dropdown menu. The background of the gear icon should turn from red to green.
    * If nothing above works, then run `roslaunch /etc/ros/robot.launch` to debug what is failing.
    * If PR2 appears to be twitching during the calibration dance, then it is likely that PR2's wheels are near a cable or something else that is preventing the caster wheel from calibrating. Move whatever is blocking the wheel out of the way and PR2 should stop twitching and finish calibrating.
    * After the calibration dance is complete, run `rosrun pr2_controller_manager pr2_controller_manager list`. The output should look like this:
    ```
    base_controller ( running )
    base_odometry ( running )
    head_camera_trigger ( running )
    head_traj_controller ( running )
    l_arm_controller ( running )
    l_forearm_cam_trigger ( running )
    l_gripper_controller ( running )
    laser_tilt_controller ( running )
    projector_controller ( running )
    projector_trigger ( running )
    prosilica_inhibit_projector_controller ( running )
    r_arm_controller ( running )
    r_forearm_cam_trigger ( running )
    r_gripper_controller ( running )
    torso_controller ( running )
    ```
If the output differs from above then something failed during startup, run `roslaunch /etc/ros/robot.launch` to debug what is failing.

5. Once `robot start` completes, you can open a new terminal and enter `setrobot c1` in order to run commands from your terminal on the robot without having to ssh in.

Enabling perception using the realsense
---
You will need to start the head-mounted realsense separately. See the README titled [[Launching Realsense Camera | Robots: PR2: Launching-Realsense-Camera]]

Enabling perception using the kinect
---
You will need to start the head-mounted kinect separately. See the readme titled [[Launching the Kinect | Resources: Kinect: Launch]].

Shutting down the robot
---
1. On a terminal ssh'ed into the robot, run `robot stop`. 
2. Press "Stop" on the physical wireless run-stop device and push the run-stop button on PR2's back.
3. Run `robot release` to release control of the robot.
4. Run `sudo pr2-shutdown` to shutdown PR2. Once the red light disappears on PR2's base you can flip the power switch on the back.
