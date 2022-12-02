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
