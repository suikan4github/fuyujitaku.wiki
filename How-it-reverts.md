## Overview
This document provides an overview of how the revert.sh script works.

## Top level procedure
1. Rervert the swap file size.
2. Copy back the original /etc/default/grub file.
3. Update the grub configuration.
4. Remove the /etc/systemd/sleep.conf.d/sleep.conf file.
5. Remove the /etc/polkit-1/rules.d/50-hibernate.rules file.
## Detailed procedure

### Rervert the swap file size
The swap file size is stored in the ./backup directory. The swap file size is reverted by using the dd command as same as the fuyujitaku.sh script.

### Copy back the original /etc/default/grub file
The original /etc/default/grub file is stored in the ./backup directory. The original /etc/default/grub file is copied back by using the cp command.

### Update the grub configuration
This is easy part.

After copying back the original /etc/default/grub file, we need to update the grub configuration.

This is done by using the update-grub command.

### Remove the /etc/systemd/sleep.conf.d/sleep.conf file
The /etc/systemd/sleep.conf.d/sleep.conf file is removed by using the rm command.

### Remove the /etc/polkit-1/rules.d/50-hibernate.rules file
The /etc/polkit-1/rules.d/50-hibernate.rules file is removed by using the rm command.

## Conclusion
After running the revert.sh script, the system will be reverted to the original state. 

User must reboot the system to apply the changes. 