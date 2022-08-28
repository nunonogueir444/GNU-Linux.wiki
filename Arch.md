# Must do

### Tune up pacman.conf
- `sudo nano /etc/pacman.conf`
- uncomment `Color` and `[multilib]; Include = /etc/pacman.d/mirrorlist` repository

### [yay](https://wiki.archlinux.org/title/AUR_helpers)
- `sudo pacman -S --needed git base-devel`
- `git clone https://aur.archlinux.org/yay.git`
- `cd yay`
- `makepkg -si`
- `yay -Y --gendb`
- `yay -Syu --devel`
- `yay -Y --devel --save` <p>
[yay GitHub](https://github.com/Jguer/yay)

# WM

### [i3](https://wiki.archlinux.org/title/i3)
- `sudo pacman -S i3` - it will install `i3-gaps` by default <p>
[My i3](https://github.com/G4NST3/GNU-Linux/wiki/i3) - [i3 GitHub](https://github.com/i3/i3) - [i3 WebSite](https://i3wm.org/)

# WM essential applications

### xrandr
- run `xrandr --output DP-0 --primary --mode 3840x2160 --pos 0x0 --output HDMI-0 --mode 1920x1080 --pos 3840x0 --scale 1.3333x1.3333` on WM startup

### [polkit-gnome](https://wiki.archlinux.org/title/Polkit)
- `sudo pacman -S polkit-gnome`
- run `/usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1` on WM startup

### nitrogen
- `sudo pacman -S nitrogen` - nitrogen --restore

### picom
- `sudo pacman -S picom`

### pa-applet / volumeicon
- `yay pa-applet-git` / `sudo pacman -S volumeicon`

### [rofi](https://wiki.archlinux.org/title/Rofi)
- `sudo pacman -S rofi` 
- bind key with `rofi -modi drun -show drun -show-icons -dpi 192` <p>
[My rofi](https://github.com/G4NST3/GNU-Linux/tree/main/home/%24USER/.config/rofi) - [rofi GitHub](https://github.com/davatorium/rofi)

### numlockx
- `sudo pacman -S numlockx` - numlockx on

### ranger
- sudo pacman -S ranger

### lxappearance
- `sudo pacman -S lxappearance breeze-icons breeze-gtk breeze-default-cursor-theme papirus-icon-theme`
- `sudo pacman -S xorg-xsetroot` and put `xsetroot -cursor_name left_ptr` to be executed when start WM(Window Manager) 



# Essential applications

### Google Chrome

### Easyeffects / Pulseeffects
- run `easyeffects --gapplication-service` - `pulseeffects --gapplication-service`  on WM startup

### gnome-terminal with transparency
- `yay gnome-terminal-transparency`

### Enable ntfs
- `sudo pacman -S ntfs-3g`

### btop, htop, nvtop
- `sudo pacman -S btop htop nvtop`

