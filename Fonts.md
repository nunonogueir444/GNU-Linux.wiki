### xfontsel
> Xorg font select
- install `xorg-xfontsel` <p>
[xfontsel Homepage](https://www.x.org/archive/X11R7.5/doc/man/man1/xfontsel.1.html#:~:text=The%20xfontsel%20application%20provides%20a,part%20names%20will%20be%20selectable.)

### clear and regenerate the font cache 
- Run `fc-cache -fv` after each or at the end of all new fonts intalled

### powerline fonts
- install `fonts-powerline` (for Arch based distros install `powerline-fonts-git`)
- you can download at https://github.com/powerline/fonts and extract to `~/.local/share/fonts` <p>
[powerline fonts on GitHub](https://github.com/powerline/fonts)
***
# Font Awesome
- `sudo apt install fonts-font-awesome fonts-fork-awesome`
***
# IBM Plex
`sudo apt install fonts-ibm-plex`
***
# Hack
`sudo apt install fonts-hack fonts-hack-otf fonts-hack-ttf fonts-hack-web`
***
# Adobe Source Code Pro
Download at https://github.com/adobe-fonts/source-code-pro and extract to `~/.local/share/fonts`
***
# Nerd Fonts
Download at https://www.nerdfonts.com/font-downloads and extract to `~/.local/share/fonts`




***
```
testing:
xfontsel
mkfontdir
xset
```