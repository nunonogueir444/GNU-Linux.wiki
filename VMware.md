# VMware host modules
credits: https://github.com/mkubecek/vmware-host-modules

# VMware enable copy paste in tiling windows manager
- Need to start `/usr/bin/vmware-user-suid-wrapper` manually or insert command into config file <br/>
Other window managers probably can start `/etc/xdg/autostart/vmware-user.desktop` automatically.

# VMware user suid wrapper dos not autostart in KDE
- Edit `/etc/xdg/startkderc` to:
```
[General] 
systemdBoot=false
```

# Mount VMware host Shared Folders in guest Linux virtual machine
- Configure Shared Folders in VMware
- Run "vmware-hgfsclient" in Linux guest to check the active shared folders in the host (example: photos)
- Create folder to mount photos shared folder (example: /home/$USER/photos/)
- Run `sudo vmhgfs-fuse .host:photos /home/$USER/photos/ -o allow_other -o uid=1000`

- To mount during the system boot add this line to "/etc/fstab" file: <br/>
`.host:photos /home/$USER/photos/ fuse.vmhgfs-fuse defaults,allow_other,uid=1000 0 0`