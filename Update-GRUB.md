In Arch linux, we can easily update grub with 1 command.

First of all, make sure that we have made the required adjustments in the **/etc/default/grub** file.

Then we can auto-generate the GRUB config based on the updated content in /etc/default/grub file.
To generate the new config files, do:

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```