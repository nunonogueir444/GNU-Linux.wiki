### Tune up pacman.conf
- `sudo nano /etc/pacman.conf`
- uncomment `Color` and `[multilib]; Include = /etc/pacman.d/mirrorlist` repository

### [yay](https://github.com/Jguer/yay)

### [i3](https://github.com/G4NST3/GNU-Linux/wiki/i3)
- [My i3](https://github.com/G4NST3/GNU-Linux/wiki/i3)

### [polkit-gnome](https://archlinux.org/packages/?name=polkit-gnome)

### [rofi](https://github.com/davatorium/rofi)
- `sudo pacman -S rofi` - [My rofi](https://github.com/G4NST3/GNU-Linux/tree/main/home/%24USER/.config/rofi)

### btop, htop, nvtop
- `sudo pacman -S btop htop nvtop`

### lxappearance
- `sudo pacman -S lxappearance breeze-icons breeze-gtk breeze-default-cursor-theme papirus-icon-theme`
- `sudo pacman -S xorg-xsetroot` and put `xsetroot -cursor_name left_ptr` to be executed when start WM(Window Manager) 

ntfs-3g