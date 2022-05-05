***
- Set the hostname: 'sudo hostnamectl hostname _**your_hostname_name**_'
***
- Add to '/etc/dnf/dnf.conf': <br/>
fastestmirror=True <br/>
max_parallel_downloads=10 <br/>
defaultyes=True <br/>
***
- Upgrade system: 'sudo dnf upgrade'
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

- Enable root Account Password/Login: <br/>
'sudo -i' <br/>
'passwd' (set the password) <br/>
'exit' <br/>
'su -' (to test login) <br/>
'exit' <br/>

- [Enabling the RPM Fusion repositories](https://docs.fedoraproject.org/en-US/quick-docs/setup_rpmfusion/)

- [Installing plugins for playing movies and music](https://docs.fedoraproject.org/en-US/quick-docs/assembly_installing-plugins-for-playing-movies-and-music)

- [Enable and install OpenH264](https://docs.fedoraproject.org/en-US/quick-docs/openh264/)

- [Install Google Chrome browser](https://docs.fedoraproject.org/en-US/quick-docs/installing-chromium-or-google-chrome-browsers/)