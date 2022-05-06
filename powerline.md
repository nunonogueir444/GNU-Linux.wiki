# Installation
`sudo apt install powerline fonts-powerline powerline-gitstatus python3-powerline-taskwarrior elpa-powerline elpa-smart-mode-line-powerline-theme`
# Usage
### Enable in bash
-Add the following to your ~/.bashrc:
```
powerline-daemon -q
POWERLINE_BASH_CONTINUATION=1
POWERLINE_BASH_SELECT=1
. /usr/share/powerline/bindings/bash/powerline.sh
```
### Enable in zsh
- Add the following to your ~/.zshrc:
```
powerline-daemon -q
. /usr/share/powerline/bindings/zsh/powerline.zsh
```
### Enable in vim
- [README](https://github.com/G4NST3/GNU-Linux/wiki/vim#integrating-with-powerline-fonts)
