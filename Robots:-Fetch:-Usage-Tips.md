## Choosing Boot OS Remotely

Currently, Fetch is dual-booting Ubuntu 14.04 and 18.04.

You can avoid plugging a monitor in to manually select the desired grub entry by using `grub-reboot`.

### One time set up

* The default entry for grub must be set to saved. One possible location for this is the GRUB_DEFAULT= line in `/etc/default/grub`
* Use `grub-set-default` to set your default entry to the one you normally use.
* Update your grub config (e.g. `update-grub`).

### Picking a reboot target

List out the menu entries with

    awk -F\' '/menuentry / {print $2}' /boot/grub/grub.cfg 

Copy the string for the one you want, then paste it as the argument to

    sudo grub-reboot <menu entry string>