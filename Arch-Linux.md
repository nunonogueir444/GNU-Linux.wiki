<img src="https://archlinux.org/static/logos/archlinux-logo-light-90dpi.d36c53534a2b.png" alt="Arch" height="100">

**THESE ARE MY CONFIGURATIONS. IF SOMETHING ARE USEFUL TO YOU DO NOT FORGET TO ADAPT IT TO YOU MACHINE AND CONFIGURATIONS**

# Must do

### Run `pacman -Sy archlinux-keyring` before running archinstall or manually installing

### pacman.conf
> tune up pacman.conf
- `sudo nano /etc/pacman.conf`
- uncomment `Color` and `[multilib]`; `Include = /etc/pacman.d/mirrorlist` repository

### yay
> AUR helper
- `sudo pacman -S --needed git base-devel`
- `git clone https://aur.archlinux.org/yay.git`
- `cd yay`
- `makepkg -si`
- `yay -Y --gendb`
- `yay -Syu --devel`
- `yay -Y --devel --save` <p>
[yay on ArchWiki](https://wiki.archlinux.org/title/AUR_helpers) - [yay on GitHub](https://github.com/Jguer/yay)

# Window Manager

### i3
> improved tiling window manager
- `sudo pacman -S i3` - it will install `i3-gaps` by default <p>
[My i3](https://github.com/nunonogueir444/GNU-Linux/wiki/i3) - [i3 on ArchWiki](https://wiki.archlinux.org/title/i3) - [i3 on GitHub](https://github.com/i3/i3) - [i3 Homepage](https://i3wm.org/)

# Window Manager essential apps

### xrandr
> utility to the RandR (Resize and Rotate)
- My xrandr command: `xrandr --output DP-0 --primary --mode 3840x2160 --pos 0x0 --output HDMI-0 --mode 1920x1080 --pos 3840x0 --scale 1.3333x1.3333` <p>
[xrandr on ArchWiki](https://wiki.archlinux.org/title/xrandr)

### polkit-gnome
> application-level toolkit
- `sudo pacman -S polkit-gnome` <p>
[polkit-gnome on ArchWiki](https://wiki.archlinux.org/title/Polkit)

### dunst
> notification-daemon

### nitrogen
> desktop background browser
- `sudo pacman -S nitrogen` <p>
[nitrogen on ArchWiki](https://wiki.archlinux.org/title/nitrogen) - [nitrogen on GitHub](https://github.com/l3ib/nitrogen/)

### picom
> compositor for Xorg
- `sudo pacman -S picom` <p>
[picom on ArchWiki](https://wiki.archlinux.org/title/Picom) - [picom on GitHub](https://github.com/yshui/picom)

### pa-applet / volumeicon
> volume control for the system tray
- `yay pa-applet-git` / `sudo pacman -S volumeicon`
- autostart the command: `pa-applet` / `volumeicon` <p>
My i3 command: <p>
```
exec_always --no-startup-id killall pa-applet
.
.
.
exec_always --no-startup-id if ! pgrep -x "pa-applet" > /dev/null; then sleep 3 && pa-applet; fi
```

### rofi
> popup window switcher
- `sudo pacman -S rofi` 
- My bind key: `rofi -modi drun -show drun -show-icons -dpi 192` <p>
[My rofi config file](https://github.com/nunonogueir444/GNU-Linux/blob/main/home/%24USER/.config/rofi/config.rasi) - [rofi on ArchWiki](https://wiki.archlinux.org/title/Rofi) - [rofi on GitHub](https://github.com/davatorium/rofi)

### numlockx
> activating numlock on bootup
- `sudo pacman -S numlockx` <p>
[numlockx on ArchWiki](https://wiki.archlinux.org/title/Activating_numlock_on_bootup)

### ranger
> text-based file manager
- `sudo pacman -S ranger` <p>
[ranger in ArchWiki](https://wiki.archlinux.org/title/ranger) - [ranger on GitHub](https://github.com/ranger/ranger) - [ranger Homepage](https://ranger.github.io/)

### lxappearance
> theme switcher for GTK+
- `sudo pacman -S lxappearance` <p>

breeze-icons breese-gtk breeze-obsidian-cursor-theme

[lxapearance on GitHub](https://github.com/lxde/lxappearance) - [GTK on ArchWiki](https://wiki.archlinux.org/title/GTK) - [uniform look for Qt and GTK apps](https://wiki.archlinux.org/title/Uniform_look_for_Qt_and_GTK_applications)

### qt5ct
> theme switcher for QT
- `sudo pacman -S qt5ct` <p>
[FIX -> QT HiDPI](https://github.com/G4NST3/GNU-Linux/wiki/HiDPI#qt) <p>
[FIX -> QT_QPA_PLATFORMTHEME environment variable is not set](https://github.com/nunonogueir444/GNU-Linux/issues/18) <p>
[FIX -> QT apps mismatched folder view background colors](https://github.com/nunonogueir444/GNU-Linux/issues/12)<p>
[qt5ct on GitHub](https://github.com/desktop-app/qt5ct) - [QT on ArchWiki](https://wiki.archlinux.org/title/qt) - [uniform look for Qt and GTK apps](https://wiki.archlinux.org/title/Uniform_look_for_Qt_and_GTK_applications)

### kvantum
> customizable SVG-based theme engine for Qt5
- `sudo pacman -S kvantum` <p>
[kvantum on GitHub](https://github.com/tsujan/Kvantum/tree/master/Kvantum) - [QT on ArchWiki](https://wiki.archlinux.org/title/qt) - [uniform look for Qt and GTK apps](https://wiki.archlinux.org/title/Uniform_look_for_Qt_and_GTK_applications)

### themes
> GTK+/QT, icons and cursor
- `sudo pacman -S breeze breeze-gtk`

# Essential applications

### google-chrome
> browser
- `yay google-chrome` <p>
[chromium on ArchWiki](https://wiki.archlinux.org/title/chromium)

### piper
> gaming mice config tool
- `sudo pacman -S piper` <p>
[piper on GitHub](https://github.com/libratbag/piper)

### dolphin
> file manager
- `yay dolphin-root` 
- `sudo pacman -S dolphin-plugins` <p>
[dolphin on ArchWiki](https://wiki.archlinux.org/title/Dolphin) - [dolphin on GitHub](https://github.com/KDE/dolphin)

### fonts
> improve fonts
- `sudo pacman -S font-manager` -> font manager application <p>
[My fonts](https://github.com/G4NST3/GNU-Linux/wiki/Fonts) - [fonts on ArchWiki](https://wiki.archlinux.org/title/fonts)


### gnome-disk-utility
- `sudo pacman -S gnome-disk-utility`

### neofetch and lolcat
- `sudo pacman -S neofetch lolcat`
- Put `neofetch | lolcat -t -s` in `~/.bashrc` or `~/.zshrc` or YOUR_SHELL

### Easyeffects / Pulseeffects
- run `easyeffects --gapplication-service` - `pulseeffects --gapplication-service`  on WM startup

### gnome-terminal with transparency
- `yay gnome-terminal-transparency`

### Enable ntfs
- `sudo pacman -S ntfs-3g`

### btop, htop, nvtop
- `sudo pacman -S btop htop nvtop`

### gvim / neovim

### tmux

### [Visual Studio Code](https://wiki.archlinux.org/title/Visual_Studio_Code)
- `yay visual-studio-code-bin`

### JAVA

- `sudo pacman -S jre-openjdk`

- `sudo pacman -S jdk-openjdk`
- `yay archlinux-java-run`

### Android Studio
- `yay android-studio`

