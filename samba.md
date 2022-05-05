### cifs-utils (client)
- `sudo apt install cifs-utils`
### samba (server)
- `sudo apt install samba`

# Webmin
- https://www.webmin.com/deb.html

# Mount Samba share on system boot

- Create a file to store the samba credentials in `/` like `/.smbcredentials` <br/>
Set root and root group ownership to the file: `sudo chown root:root /.smbcredentials` <br/>
Set permition that only root can only read: `sudo chmod 400 /.smbcredentials`
- Create directory to mount the share. <br/>
-Add to `/etc/fstab` like: <br/>
`//SAMBA_SHARE /CREATED_DIR_TO_MOUNT cifs _netdev,credentials=/.smbcredentials,uid=USERNAME,gid=USERNAME_GROUP 0 0`
- Run `systemctl daemon-reload`
- Test your mount: `sudo mount -a`

credits: https://www.samba.org/~ab/output/htmldocs/manpages-3/mount.cifs.8.html
***
```
TESTING
atributes: _netdev,noauto,x-systemd.automoun
sudo systemctl daemon-reload
sudo systemctl restart remote-fs.target
sudo systemctl restart local-fs.target
