# root login
- `sudo -i`
# drivers
`sudo ubuntu-drivers autoinstall`
# Essential Packages
### Google Chrome
- https://www.google.com/chrome
### [i3](https://github.com/G4NST3/GNU-Linux/wiki/i3)
### linux-headers-amd64
- `sudo apt install linux-headers-amd64`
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
### gnome-disk-utility
- `sudo apt install gnome-disk-utility`
### nitrogen
- `sudo apt install nitrogen` <br/>
Put `nitrogen --restore` to be executed when start WM(Window Manager) 
### [picom](https://github.com/G4NST3/GNU-Linux/wiki/picom)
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
### [zsh](https://github.com/G4NST3/GNU-Linux/wiki/zsh)
### [powerline](https://github.com/G4NST3/GNU-Linux/wiki/powerline)
### Fonts
- `sudo apt install font-manager` - [README](https://github.com/G4NST3/GNU-Linux/wiki/Fonts)
### neofetch and lolcat
- `sudo neofetch lolcat` <br/>
Put `neofetch | lolcat -t -s` in the top of `~/.bashrc` or `~/.zshrc`
### [polybar](https://github.com/G4NST3/GNU-Linux/wiki/polybar)
