# Credits
- [openSUSE Wiki](https://en.opensuse.org/Main_Page)
- [openSUSE Portal: Tumbleweed](https://en.opensuse.org/Portal:Tumbleweed)
***
# Update System
`sudo zypper update` `sudo zypper dist-upgrade` `sudo zypper inr`
***
# Packman Repository
- `sudo zypper ar -cfp 90 http://ftp.gwdg.de/pub/linux/misc/packman/suse/openSUSE_Tumbleweed packman`
- `sudo zypper dup --from packman --allow-vendor-change`
- `sudo zypper inr`
***
# Additional Package Repositories
- https://en.opensuse.org/Additional_package_repositories
***
# NVIDIA
- `zypper addrepo --refresh https://download.nvidia.com/opensuse/tumbleweed NVIDIA`
- `sudo zypper inr`

(optional) Set Sync to VBlank off: `nvidia-settings --load-config-only --assign="SyncToVBlank=0"` <br/>
(optional) Set PowerMizer to Max Performance: `nvidia-settings -a "[gpu:0]/GpuPowerMizerMode=1"`

credits: https://en.opensuse.org/SDB:NVIDIA_drivers
***
# i3
- My i3 Wiki - https://github.com/G4NST3/GNU-Linux/wiki/i3
***
# flatpak
- https://flatpak.org/setup/openSUSE
***
# snap
- https://snapcraft.io/docs/installing-snap-on-opensuse
***
# Essential Packages
### Google Chrome
- Just download and install from [Official Site](https://www.google.com/chrome)

### Audio
- `sudo zypper install easyeffects pipewire-alsa pipewire-pulseaudio pulseaudio-utils`
- Put `easyeffects --gapplication-service` to be executed when start WM(Window Manager)

### Git
- `sudo zypper install git`

### X Compositor
- picom: `sudo zypper install picom` - https://github.com/yshui/picom
- `install -D /usr/share/doc/packages/picom/picom.sample.conf ~/.config/picom/picom.conf`

### Text Editor
- Neovim: My Neovim Wiki - https://github.com/G4NST3/GNU-Linux/wiki/Neovim
- vim: My vim Wiki - https://github.com/G4NST3/GNU-Linux/wiki/vim

### Wallpaper Manager
- nitrogen: `sudo zipper in nitrogen` - https://github.com/l3ib/nitrogen
- Put `nitrogen --restore` to be executed when start WM(Window Manager) 

### Theme Manager
##### GTK+
- lxappearance: `sudo zipper in lxappearance breeze5-cursors breeze5-icons` - https://github.com/lxde/lxappearance

### Resource Monitor 
- btop: `sudo zypper in btop` - https://github.com/aristocratos/btop
- htop: `sudo zypper in htop` - https://github.com/htop-dev/htop

### Terminal
- terminator: `sudo zypper in terminator`

# Application launcher
- rofi: `sudo zypper in rofi` - https://github.com/davatorium/rofi

### File Explorer
- PCManFM: `sudo zypper in pcmanfm`
