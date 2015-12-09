## Server Hostname
The standard way of changing a hostname on Ubuntu/Debian-based linux systems is to modify the `/etc/hostname` file.

This file currently gets overwritten on reboot with our MediaTemple servers. Therefore, the file must be modified with special file attributes to prevent changes on reboot.

In order to set or change the hostname, run the following command to unlock the file.
`chattr -i /etc/hostname`

Then, edit the file `/etc/hostname` with your standard editor (vi, emacs, nano, etc).

Finally, run the file lock command.
`chattr +i /etc/hostname`

The server must be reboot for the changes to take effect. Once reboot, the command line should reflect the correct server hostname, and any scripts that email and refer to the hostname will have the new hostname in the emails (ex logwatch).

## MediaTemple Hostname
Media Temple has their own hostname, which is primarily used to show the server list on the main page. This server alias can be updated by clicking on the server <kbd>Admin</kbd> button and then <kbd>View/Edit Reverse DNS Records</kbd>. 

Then click the <u>hostname</u> link in the middle of the explanation paragraph.

Update the record by selecting from a pre-defined domain dropdown list.

* Note: If the domain does not exist in the dropdown, you must contact MediaTemple support in order to have them manually set the rDNS record. The only options in the dropdown are either manually added domains or domains that have been purchased or added to the MediaTemple account by the customer.

## Reverse DNS Pointer Record
To update the rDNS record, go to the MediaTemple homepage. Click on the server <kbd>Admin</kbd> button and then <kbd>View/Edit Reverse DNS Records</kbd>. 

Update the record by selecting from a pre-defined domain dropdown list.

* Note: If the domain does not exist in the dropdown, you must contact MediaTemple support in order to have them manually set the rDNS record. The only options in the dropdown are either manually added domains or domains that have been purchased or added to the MediaTemple account by the customer.