## Documentation

There is [sparse documentation](http://docs.freekuri.com) from Mayfield.

## Disable firewall

This may be reenabled on reboot

    sudo iptables -F

## Disable default software (gizmo)

    sudo service gizmo stop

To enable it again

   sudo service gizmo start