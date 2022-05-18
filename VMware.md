# Installation
- Download: https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html
- Make the file executable: `chmod +x VMware-Workstation-Full-16.2.3-19376536.x86_64.bundle`
- Install: `sudo ./VMware-Workstation-Full-16.2.3-19376536.x86_64.bundle`
***
# VMware host modules
- https://github.com/mkubecek/vmware-host-modules
# Enable VMware copy/paste in tiling windows manager
- Put `vmware-user-suid-wrapper` to be executed when start WM(Window Manager)
# vmware-user-suid-wrapper do not autostart in KDE
- Edit `[General]` in `/etc/xdg/startkderc` to `systemdBoot=false`
# Mount VMware host Shared Folders in guest Linux virtual machine
- Configure Shared Folders in VMware
- Run "vmware-hgfsclient" in Linux guest to check the active shared folders in the host (example: photos)
- Create folder to mount photos shared folder (example: /home/$USER/photos/)
- Run `sudo vmhgfs-fuse .host:photos /home/$USER/photos/ -o allow_other -o uid=1000`
- To mount during the system boot add this line to `/etc/fstab` file: <br/>
`.host:photos /home/$USER/photos/ fuse.vmhgfs-fuse defaults,allow_other,uid=1000 0 0`