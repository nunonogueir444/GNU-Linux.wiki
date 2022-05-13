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
# flatpak
- https://flatpak.org/setup/openSUSE
***
# snap
- https://snapcraft.io/docs/installing-snap-on-opensuse
***
# Essential Packages
### Google Chrome Repository:
- Just download and install from [Official Site](https://www.google.com/chrome)
### Audio
- `sudo zypper install easyeffects pipewire-alsa pipewire-pulseaudio`
- Put `easyeffects --gapplication-service` to be executed when start WM(Window Manager)
### Git
- `sudo zypper install git`
### picom
- `sudo zypper install picom`
- `install -D /usr/share/doc/packages/picom/picom.sample.conf ~/.config/picom/picom.conf`
***
# lxappearance
- `sudo apt install lxappearance breeze5-cursors breeze5-icons`
- Put xsetroot -cursor_name left_ptr to be executed when start WM(Window Manager)
-
-
-
-
-
-
-
-
-
-
- htop ->
```
sudo zypper install htop
```

sudo zypper install bspwm

sudo zypper install terminator

sudo zypper install rofi

sudo zypper install pcmanfm

sudo zypper install gvim

- Sublime Text - https://www.sublimetext.com/docs/linux_repositories.html#zypper

- [bspwm](https://github.com/baskerville/bspwm) tilling window manager: 
```
sudo zypper install bspwm
```
```
install -D /usr/share/doc/packages/bspwm/examples/bspwmrc ~/.config/bspwm/bspwmrc
```
```
install -D /usr/share/doc/packages/bspwm/examples/sxhkdrc ~/.config/sxhkd/sxhkdrc
```
HOW TO configure bspwm [HERE](https://github.com/baskerville/bspwm) and check my bspwmrc config file [HERE](https://github.com/G4NST3/linux-configuration-files/tree/main/home/%24USER/.config/bspwm) and sxhkdrc [HERE](https://github.com/G4NST3/linux-configuration-files/tree/main/home/%24USER/.config/sxhkd)

- timeshift -> needs package `cronie`