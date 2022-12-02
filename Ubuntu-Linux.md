***
- Update and upgrade Ubuntu Linux:
```
sudo apt update
```
```
sudo apt upgrade
```
```
sudo snap refresh
```
***
- (Optional) KDE Plasma Desktop:
```
sudo apt install kde-plasma-desktop plasma-workspace-wayland
```
***
- (Optional) Xfce Desktop:
```
sudo apt install xfce4`
```
***
- Install [Google Chrome](https://www.google.com/intl/en_us/chrome/):
```
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
```
```
sudo apt install ./google-chrome-stable_current_amd64.deb
```
```
rm ./google-chrome-stable_current_amd64.deb
```
***
- [gvim](https://github.com/vim/vim) -> text editor:
```
sudo apt install vim-gtk
```
***
- [terminator](https://github.com/gnome-terminator/terminator) -> terminal emulator: 
```
sudo apt install terminator
```
***
- [rofi](https://github.com/davatorium/rofi) -> window switcher, run dialog, ssh-launcher and dmenu replacement:
```
sudo apt install rofi
```
create config file:
```
mkdir -p ~/.config/rofi
```
```
rofi -dump-config > ~/.config/rofi/config.rasi
```
Check my rofi config file [HERE](https://github.com/G4NST3/linux-configuration-files/tree/main/home/%24USER/.config/rofi)
***
- [bspwm](https://github.com/baskerville/bspwm) -> tilling window manager and [sxhkd](https://github.com/baskerville/sxhkd) -> X hotkey daemon:
```
sudo apt install bspwm sxhkd
```
How to configure bspwm [HERE](https://github.com/baskerville/bspwm) and check my bspwmrc config file [HERE](https://github.com/G4NST3/linux-configuration-files/tree/main/home/%24USER/.config/bspwm) and sxhkdrc [HERE](https://github.com/G4NST3/linux-configuration-files/tree/main/home/%24USER/.config/sxhkd)
***

# root login
- `sudo -i`
# drivers
`sudo ubuntu-drivers autoinstall`
# Essential Packages
### Restricted Extras
- `sudo apt-get install ubuntu-restricted-extras`
### Google Chrome
- https://www.google.com/chrome
### [i3](https://github.com/G4NST3/GNU-Linux/wiki/i3)
### build-essential
- `sudo apt install build-essential`
### pulseeffects
- `sudo apt install pulseeffects volumeicon-alsa`
- Put `volumeicon` to be executed when start WM(Window Manager) 
### rofi
- `sudo apt install rofi`
### btop, htop, nvtop
- `sudo apt install btop htop nvtop`
### [vim](https://github.com/G4NST3/GNU-Linux/wiki/vim)
### ranger
- `sudo apt install ranger`
### lxpolkit
- `sudo apt install lxpolkit`
- Put `lxpolkit` to be executed when start WM(Window Manager) 
### terminator, konsole
- `sudo apt install terminator konsole`
### git and curl
- `sudo apt install git wget curl`
### nitrogen
- `sudo apt install nitrogen` <br/>
Put `nitrogen --restore` to be executed when start WM(Window Manager) 
### [picom](https://github.com/G4NST3/GNU-Linux/wiki/picom)
### lxappearance
- `sudo apt install lxappearance breeze-gtk-theme breeze-icon-theme breeze-cursor-theme papirus-icon-theme`
- Put `xsetroot -cursor_name left_ptr` to be executed when start WM(Window Manager) 
### numlockx
- `sudo apt install numlockx` <br/>
Put `numlockx on` to be executed when start WM(Window Manager)
### volumeicon
- `sudo apt install volumeicon-alsa` <br/>
Put `volumeicon` to be executed when start WM(Window Manager)
### Spotify
- [README](https://www.spotify.com/us/download/linux)
### Timeshift
- `sudo apt install timeshift btrfs-progs`
### Razer drivers
- `sudo apt install openrazer-meta` <br/>
https://openrazer.github.io/#download <br/>
https://software.opensuse.org/download.html?project=hardware%3Arazer&package=openrazer-meta
- Install polychromatic: https://polychromatic.app/download/debian
### Logitech gaming mice drivers
- `sudo apt install piper` - [README](https://github.com/libratbag/piper)
### VMware
- [VMware download](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html) - [README](https://github.com/G4NST3/GNU-Linux/wiki/VMware)
### psensor
- `sudo apt install psensor lm-sensors`
### qt5ct, kvantum
- `sudo apt install qt5ct qt5-style-kvantum adwaita-qt`- [README](https://github.com/G4NST3/GNU-Linux/wiki/QT_QPA_PLATFORMTHEME-environment-variable-is-not-set)
### Dolphin
- `sudo apt install dolphin` - [README](https://github.com/G4NST3/GNU-Linux/wiki/Dolphin)
### [zsh](https://github.com/G4NST3/GNU-Linux/wiki/zsh)
### [powerline](https://github.com/G4NST3/GNU-Linux/wiki/powerline)
### Fonts
- `sudo apt install font-manager` - [README](https://github.com/G4NST3/GNU-Linux/wiki/Fonts)
### neofetch and lolcat
- `sudo apt install neofetch lolcat` <br/>
Put `neofetch | lolcat -t -s` in the top of `~/.bashrc` or `~/.zshrc`
### [polybar](https://github.com/G4NST3/GNU-Linux/wiki/polybar)
### Google Drive
- sudo apt install gnome-online-accounts
- login by gnome
