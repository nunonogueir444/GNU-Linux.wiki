### xfontsel
> Xorg font select
- install `xorg-xfontsel` <p>
  - To see special characters (Unicode), you need to use a font which supports the ISO-10646 encoding <p>
[xfontsel Homepage](https://www.x.org/archive/X11R7.5/doc/man/man1/xfontsel.1.html#:~:text=The%20xfontsel%20application%20provides%20a,part%20names%20will%20be%20selectable.)

### Clear and regenerate the font cache 
- Run `fc-cache -fv` after each or at the end of all new fonts intalled

### Xorg Fonts
- install `xorg-fonts-100dpi` `xorg-fonts-75dpi` `xorg-fonts-cyrillic` `xorg-fonts-misc`

### Nerd Fonts
- for Arch based distros install `nerd-fonts-complete` <p>
[Nerd Fonts on GitHub](https://github.com/ryanoasis/nerd-fonts) - [Nerd Fonts Homepage](https://www.nerdfonts.com/)

### Powerline Fonts
- for Arch based distros install `powerline-fonts-git`
- you can download at https://github.com/powerline/fonts and extract to `~/.local/share/fonts` <p>
[Powerline Fonts on GitHub](https://github.com/powerline/fonts)

### Font Awesome
- for Arch based distros install `ttf-font-awesome` `ttf-font-awesome-4` `ttf-font-awesome-5` `awesome-terminal-fonts` `awesome-terminal-fonts-patched` <p>
[Font Awesome Homepage](https://fontawesome.com/)

### IBM Plex Font
- for Arch based distros install `ttf-ibm-plex` <p>
[IBM Plex Homepage](https://www.ibm.com/plex/)

### Hack Font
- for Arch based distros install `ttf-hack` - (`powerline-fonts-git` package already has Hack Font installed) <p>
[Hack Font Homepage](https://sourcefoundry.org/hack/)

### Adobe Source Code Pro Fonts
- for Arch based distros install `adobe-source-code-pro-fonts` <p>
[Adobe Source Code Pro on GitHub](https://github.com/adobe-fonts/source-code-pro) - [Adobe Source Code Pro Homepage](https://adobe-fonts.github.io/source-code-pro/)

### Devicons
- for Arch based distros install `ttf-devicons` <p>

### Windows Fonts
- for Arch based distros install `ttf-ms-win11-auto` <p>

***
```
testing:
xfontsel
mkfontdir
xset
```