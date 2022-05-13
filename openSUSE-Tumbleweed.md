***
- Update system:
```
sudo zypper update
```
```
sudo zypper dist-upgrade
```
***
- [openSUSE Wiki](https://en.opensuse.org/Main_Page)
***
- [openSUSE Portal:Tumbleweed](https://en.opensuse.org/Portal:Tumbleweed)
***
- [Additional package repositories](https://en.opensuse.org/Additional_package_repositories#Packman)
***
- Packman repository:
```
sudo zypper ar -cfp 90 http://ftp.gwdg.de/pub/linux/misc/packman/suse/\
openSUSE_Tumbleweed/ packman
```
```
sudo zypper dup --from packman --allow-vendor-change
```
***
- Google Chrome Repository:
```
sudo zypper ar http://dl.google.com/linux/chrome/rpm/stable/x86_64 Google-Chrome
```
- Google Repository Signing Key -> Check https://www.google.com/linuxrepositories/ on **_Command line key installation for RPM_** topic.
***
- Third Party Drivers -> Check [openSUSE Portal:Tumbleweed](https://en.opensuse.org/Portal:Tumbleweed) Third Party Drivers topic.
***
- htop ->
```
sudo zypper install htop
```
***
sudo zypper install bspwm
***
sudo zypper install terminator
***
sudo zypper install rofi
***
sudo zypper install pcmanfm
***
sudo zypper install gvim
***
- Sublime Text - https://www.sublimetext.com/docs/linux_repositories.html#zypper
***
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
***
- timeshift -> needs package `cronie`