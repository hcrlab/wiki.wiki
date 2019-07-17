> This page collects information available in separate parts of the wiki to make it easier for people to use Kuri's basic capabilities. Logins are in the private wiki, so this information needs to be distributed to anyone who doesn't have access to that repository.

Kuri's default software can be turned off and on from within the robot's built in computer. Follow these steps to toggle the software. These steps will only work within the CSE network (any device connected via ethernet or Wi-Fi on `eduroam` or `University of Washington` within CSE1 or CSE2), as Kuri is configured to autoconnect to the `CSE-local` SSID. If you move the robot to another building, you'll have to use the app to connect the robot to another network. You can ask for the app login information to do this.

1. SSH into Kuri. You'll need to know the robot's hostname, user account and password. Open a terminal, then:

    ````
    ssh <user>@<hostname>
    ````
2. Once you have successfully logged into the robot, to start the default software:

    ````
    sudo service gizmo start
    ````
    
   This command needs to be run every time the robot is rebooted, as the default software is disable by default to make development easier.

