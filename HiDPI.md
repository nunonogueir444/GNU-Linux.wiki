# Useful Links
- https://wiki.archlinux.org/title/HiDPI
# Global
- Put in `~/.Xresources`:
```
Xft.dpi: 144

Xft.autohint: 0
Xft.lcdfilter:  lcddefault
Xft.hintstyle:  hintfull
Xft.hinting: 1
Xft.antialias: 1
Xft.rgba: rgb
```
# QT
- Put `QT_SCREEN_SCALE_FACTORS=1.5` in `/etc/environment`
# Spotify
- `spotify --force-device-scale-factor=1.5` <br/>
Edit desktop entry in `/usr/local/share/applications/spotify.desktop` with `Exec=spotify --force-device-scale-factor=1.5 %U`