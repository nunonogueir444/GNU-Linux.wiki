### Enable root account/login
- `sudo -i` and enter your user password
- `passwd` then type your root password and confirm
- logout and type `su -` to test root login

### Set the hostname
- `sudo hostnamectl hostname YOUR_HOSNAME_NAME`

### Tune up your dnf.conf
- Add to `/etc/dnf/dnf.conf`:
```
fastestmirror=True
max_parallel_downloads=20
defaultyes=True
```

### i3
- `sudo dnf install i3-gaps`

### WM essential applications
- `sudo dnf install numlockx` - numlockx on
- `sudo dnf install nitrogen` - nitrogen --restore
- `sudo dnf install picom`
- `sudo dnf install volumeicon`
- `sudo dnf install rofi` - rofi -modi drun -show drun -show-icons -dpi 144
- `sudo dnf install pcmanfm`
- `sudo dnf install terminator`
- `sudo dnf install polkit-gnome` - /usr/libexec/polkit-gnome-authentication-agent-1








***

### Development Tools
- `sudo dnf -y install @development-tools`
- `sudo dnf -y install kernel-headers kernel-devel dkms elfutils-libelf-devel qt5-qtx11extras`
***
- (OPTIONAL) Install KDE Plasma: `sudo dnf groupinstall "KDE Plasma Workspaces"`
***
- (OPTIONAL) Install Xfce Desktop: `sudo dnf groupinstall "Xfce Desktop"`
***
- (OPTIONAL) Install LXDE Desktop: `sudo dnf groupinstall "LXDE Desktop"`
```
sudo dnf install volumeicon
```
***
- (OPTIONAL) Install LXQt Desktop: `sudo dnf groupinstall "LXQt Desktop"`

- (OPTIONAL) [Replace pipewire with pulseaudio](https://github.com/G4NST3/Linux-Troubleshooters/wiki/Replace-pipewire-with-pulseaudio-in-Fedora-Linux)


- [Enabling the RPM Fusion repositories](https://docs.fedoraproject.org/en-US/quick-docs/setup_rpmfusion/)

- [Installing plugins for playing movies and music](https://docs.fedoraproject.org/en-US/quick-docs/assembly_installing-plugins-for-playing-movies-and-music)

- [Enable and install OpenH264](https://docs.fedoraproject.org/en-US/quick-docs/openh264/)

- [Install Google Chrome browser](https://docs.fedoraproject.org/en-US/quick-docs/installing-chromium-or-google-chrome-browsers/)

- terminator -> terminal emulator: ´sudo dnf install terminator´

- [gvim](https://github.com/vim/vim) -> text editor: ´sudo dnf install gvim´

- [htop](https://github.com/htop-dev/htop) -> cross-platform interactive process viewer

- [pcmanfm](https://github.com/lxde/pcmanfm) -> extremely fast and lightweight file manager: ´sudo dnf install pcmanfm´

- [ranger](https://github.com/ranger/ranger) -> A VIM-inspired filemanager for the console: ´sudo dnf install ranger´

- [rofi](https://github.com/davatorium/rofi) -> window switcher, run dialog, ssh-launcher and dmenu replacement: ´sudo dnf install rofi´ - config file: ´~/.config/rofi/config.rasi´

- [bspwm](https://github.com/baskerville/bspwm) tilling window manager: <br/>
´sudo dnf install bspwm´ - config file: ´~/.config/bspwm/bspwmrc´ (the file bspwmrc needs to be executable) <br/>
´sudo dnf install sxhkd´ - config file: ´~/.config/sxhkd/sxkdrc´ <br/>

- [nitrogen](https://github.com/l3ib/nitrogen) -> desktop background setter for X Window: ´sudo dnf install nitrogen´

- [lxappearance](https://github.com/lxde/lxappearance) -> desktop-independent theme switcher for GTK+: ´sudo dnf install lxappearance´

- polybar -> customizable status bar: ´sudo dnf install polybar´ <br/>
https://github.com/polybar/polybar -> all configurations <br/>
See also my polybar congiguration files [HERE](https://github.com/G4NST3/linux-configuration-files/tree/main/home/%24USER/.config/polybar)

- snap

- webmin -> web-based interface for system administration: [´Installation´](https://www.webmin.com/rpm.html) -> ([must have root account enable](https://github.com/G4NST3/Linux-Troubleshooters/wiki/Enable-root-Account-Password-Login-in-Fedora-Linux)) <br/>
Check your webmin control panel -> https://localhost:10000/ (Username: root, Password: _**your_root_password**_)

- [Apache HTTP Server](https://docs.fedoraproject.org/en-US/quick-docs/getting-started-with-apache-http-server/) -> web server: ´sudo dnf install httpd´ <br/>
enable auto start of HTTPD service at boot: ´sudo systemctl enable httpd.service´ <br/>
start httpd service: ´sudo systemctl start httpd.service´ <br/>
Check your Apache HTTP Server -> http://localhost/

- [MariaDB](https://docs.fedoraproject.org/en-US/quick-docs/installing-mysql-mariadb/) -> fork of MySQL database: ´sudo dnf install mariadb-server´ <br/>
1- enable auto start of mariadb service at boot: ´sudo systemctl enable mariadb.service´ <br/>
2- start mariadb service: ´sudo systemctl start mariadb.service´ <br/>
3- [start the secure installation assistant](https://fedoraproject.org/wiki/MariaDB): ´sudo mysql_secure_installation´ (I recommend answer YES to all questions) <br/>
? Switch to unix_socket authentication [Y/n] <br/>
? Change the root password? [Y/n] (Do not use system's root account password. Use a different strong password, since this is a separate authentication for a MySQL user called "root".)<br/>
? Remove anonymous users? [Y/n] <br/>
? Disallow root login remotely? [Y/n] <br/>
? Remove test database and access to it? [Y/n] <br/>
? Reload privilege tables now? [Y/n] <br/>

- phpMyAdmin -> web-based frontend for mysql databases: ´sudo dnf install phpmyadmin´ -> ([must have root account enable](https://github.com/G4NST3/Linux-Troubleshooters/wiki/Enable-root-Account-Password-Login-in-Fedora-Linux)) <br/>
Check your phpMyAdmin control panel -> http://localhost/phpMyAdmin/ (Username: root, Password: _**your_mariadb_root_password**_)

### Visual Studio Code
- `sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc`
- `sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'`
- `dnf check-update`
- `sudo dnf install code`

