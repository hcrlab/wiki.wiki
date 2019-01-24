## Documentation

There is [sparse documentation](http://docs.freekuri.com) from Mayfield.

## Disable firewall (temporary)

This may be reenabled on reboot

    sudo iptables -F

## Disable firewall (permanent)

Probably don't need to, but all the rules are under

    sudo vi /etc/iptables

Uncomment the "two-way ROS comms" line to open up ROS ports

## Disable default software (gizmo)

    sudo service gizmo stop

To enable it again

   sudo service gizmo start