### Tune up pacman.conf
- `sudo nano /etc/pacman.conf`
- uncomment `Color` and `[multilib]; Include = /etc/pacman.d/mirrorlist` repository

### [yay](https://github.com/Jguer/yay)
- `sudo pacman -S --needed git base-devel`
- `git clone https://aur.archlinux.org/yay.git`
- `cd yay`
- `makepkg -si`
- `yay -Y --gendb`
- `yay -Syu --devel`
- `yay -Y --devel --save`

### [i3](https://wiki.archlinux.org/title/i3)
- `sudo pacman -S i3` - it will install `i3-gaps` by default <p>
[My i3](https://github.com/G4NST3/GNU-Linux/wiki/i3) - [i3 GitHub](https://github.com/i3/i3) - [i3 WebSite](https://i3wm.org/)

### [polkit-gnome](https://wiki.archlinux.org/title/Polkit)
- `sudo pacman -S polkit-gnome`
- run on WM startup `/usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1`

### [rofi](https://github.com/davatorium/rofi)
- `sudo pacman -S rofi` - [My rofi](https://github.com/G4NST3/GNU-Linux/tree/main/home/%24USER/.config/rofi)

### btop, htop, nvtop
- `sudo pacman -S btop htop nvtop`

### lxappearance
- `sudo pacman -S lxappearance breeze-icons breeze-gtk breeze-default-cursor-theme papirus-icon-theme`
- `sudo pacman -S xorg-xsetroot` and put `xsetroot -cursor_name left_ptr` to be executed when start WM(Window Manager) 

ntfs-3g