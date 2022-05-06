# Instalation
- `sudo apt install zsh zsh-antigen zsh-autosuggestions zsh-syntax-highlighting zsh-theme-powerlevel9k`
# Useful links
- zsh - https://www.zsh.org
- zsh antigen - https://github.com/zsh-users/antigen
- zsh auto suggestions - https://github.com/zsh-users/zsh-autosuggestions
- zsh syntax highlighting - https://github.com/zsh-users/zsh-syntax-highlighting
- zsh powerlevel9k - https://github.com/Powerlevel9k/powerlevel9k
- zsh powerlevel10k(unsupported by Debian) - https://github.com/romkatv/powerlevel10k
# Usage
- ``chsh -s /bin/zsh`` to change to zsh shell <br/>
`chsh -s /bin/bash` to change back to bash shell
### zsh-antigen
- Use zsh-antigen bundle and create `.zshrc` config file [EXAMPLE](https://github.com/zsh-users/antigen#usage) in home dir ten restart login then open terminal <br/>
Check [HERE](https://github.com/G4NST3/GNU-Linux/blob/main/home/%24USER/.zshrc) my configuration file
### zsh auto suggestions
- Add `source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh` to `~/.zshrc` file
### powerlevel9k
- Install for zsh-antigen (this case): <br/>
https://github.com/Powerlevel9k/powerlevel9k/wiki/Install-Instructions#option-4-install-for-antigen <br/>
Comment all the `antigen theme x?x?x?x?x?x?x` in ~/.zshrc
- source installation: <br/>
Add `source /usr/share/powerlevel9k/powerlevel9k.zsh-theme` to `~/.zshrc` file
### powerlevel10k
- Install for zsh-antigen (this case): <br/>
https://github.com/romkatv/powerlevel10k#antigen <br/>
Comment all the `antigen theme x?x?x?x?x?x?x` in ~/.zshrc
- source installation: https://github.com/romkatv/powerlevel10k#manual
### Fonts
- `sudo apt install font-manager` - [README](https://github.com/G4NST3/GNU-Linux/wiki/Fonts)