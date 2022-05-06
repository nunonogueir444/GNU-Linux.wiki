# sudo
- Run `su -` then `adduser USERNAME sudo` then reboot the machine
# /etc/apt/sources.list
- Add `contrib` and `non-free` to main, security and updates sources
- Run `sudo apt update` then `sudo apt upgrade` and reboot the machine if needed
# backports
- Add the backports (**_bullseye_** version for example) source to `/etc/apt/sources.list`:
```
deb http://deb.debian.org/debian bullseye-backports main contrib non-free
deb-src http://deb.debian.org/debian bullseye-backports main contrib non-free
```
- Run `sudo apt update` then `sudo apt upgrade` and reboot the machine if needed
# Essential Packages
### firmware-linux
- `sudo apt install firmware-linux` then reboot the machine
### Google Chrome
- https://www.google.com/chrome
### linux-headers-amd64
- `sudo apt install linux-headers-amd64`
### NVIDIA graphics driver
- `sudo apt install -t bullseye-backports nvidia-driver firmware-misc-nonfree` then reboot the machine
- (optional) Set Sync to VBlank off: `nvidia-settings --load-config-only --assign="SyncToVBlank=0"`
- (optional) Set PowerMizer to Max Performance: `nvidia-settings -a "[gpu:0]/GpuPowerMizerMode=1"`
- Install `mesa-utils` package `sudo apt install mesa-utils` and check the driver `glxinfo -B`
### build-essential
- `sudo apt install build-essential`
### i3
- `sudo apt install i3` - [README](https://github.com/G4NST3/GNU-Linux/tree/main/home/%24USER/.config/i3)
### pulseeffects
- `sudo apt install pulseeffects volumeicon-alsa`
- Put `volumeicon` to be executed when start WM(Window Manager) 
### rofi
- `sudo apt install rofi`
### btop, htop, nvtop
- `sudo apt install btop htop nvtop`
### vim
- `sudo apt install vim vim-gtk3 vim-airline` - [README](https://github.com/G4NST3/GNU-Linux/wiki/vim)
### ranger
- `sudo apt install ranger`
### lxpolkit
- `sudo apt install lxpolkit`
- Put `lxpolkit` to be executed when start WM(Window Manager) 
### terminator, konsole
- `sudo apt install terminator konsole`
### git and curl
- `sudo apt install git wget curl`
### gnome-disk-utility
- `sudo apt install gnome-disk-utility`
### nitrogen
- `sudo apt install nitrogen` <br/>
Put `nitrogen --restore` to be executed when start WM(Window Manager) 
### picom
- `sudo apt install picom` - [README](https://github.com/G4NST3/linux-configuration-files/tree/main/home/%24USER/.config/picom)
### lxappearance
- `sudo apt install lxappearance gtk3-engines-breeze breeze-icon-theme breeze-cursor-theme`
- Put `xsetroot -cursor_name left_ptr` to be executed when start WM(Window Manager) 
### numlockx
- `sudo apt install numlockx` <br/>
Put `numlockx on` to be executed when start WM(Window Manager)
### volumeicon
- `sudo apt install volumeicon-alsa` <br/>
Put `volumeicon` to be executed when start WM(Window Manager)
### Spotify
- `curl -sS https://download.spotify.com/debian/pubkey_5E3C45D7B312C643.gpg | sudo apt-key add - echo "deb http://repository.spotify.com stable non-free" | sudo tee /etc/apt/sources.list.d/spotify.list`
- `sudo apt-get update` then `sudo apt-get install spotify-client`
### Timeshift
- `sudo apt install timeshift btrfs-progs`
### sublime-text
- https://www.sublimetext.com/docs/linux_repositories.html
### Razer drivers
- `sudo apt install openrazer-meta` <br/>
https://openrazer.github.io/#download <br/>
https://software.opensuse.org/download.html?project=hardware%3Arazer&package=openrazer-meta
- Install polychromatic: https://polychromatic.app/download/debian
### Logitech gaming mice drivers
- `sudo apt install piper` - [README](https://github.com/libratbag/piper)
### VMware
- [VMware download](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html) - [README](https://github.com/G4NST3/GNU-Linux/wiki/VMware)
### Visual Studio Code
- https://code.visualstudio.com/docs/setup/linux
### Atom
- https://flight-manual.atom.io/getting-started/sections/installing-atom
### VSCodium
- https://vscodium.com/#install
### psensor
- `sudo apt install psensor lm-sensors hddtemp`
### qt5ct, kvantum
- `sudo apt install qt5ct qt5-style-kvantum adwaita-qt`- [README](https://github.com/G4NST3/GNU-Linux/wiki/QT_QPA_PLATFORMTHEME-environment-variable-is-not-set)
### Dolphin
- `sudo apt install dolphin` - [README](https://github.com/G4NST3/GNU-Linux/wiki/Dolphin)
### zsh
- `sudo apt install zsh zsh-antigen zsh-autosuggestions zsh-syntax-highlighting zsh-theme-powerlevel9k` - [README](https://github.com/G4NST3/GNU-Linux/wiki/zsh)
### powerline
- `sudo apt install powerline fonts-powerline powerline-gitstatus python3-powerline-taskwarrior elpa-powerline elpa-smart-mode-line-powerline-theme` - [README](https://github.com/G4NST3/GNU-Linux/wiki/powerline)
### Fonts
- `sudo apt install font-manager` - [README](https://github.com/G4NST3/GNU-Linux/wiki/Fonts)