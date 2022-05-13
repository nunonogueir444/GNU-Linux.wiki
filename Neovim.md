# Credits
- https://neovim.io
***
# Instalation
- `sudo zypper in neovim neovim-gtk`
***
# Usage
### vim-plug
- Install vim-plug: https://github.com/junegunn/vim-plug
- Create the config file `~/.config/nvim/init.vim`
- There is no `init.vim` default so [CHECK HERE](https://github.com/G4NST3/GNU-Linux/blob/main/home/%24USER/.config/nvim/init.vim) my config file
- Restart nvim and run :PlugInstall
### Plugins
- To install new plugins visit: https://vimawesome.com or/and https://github.com/topics/vim-plugins
- Search for the plug and copy it to `~/.config/nvim/init.vim` like: `Plug 'x?x?x?x/x?x?x?x'` NOT-> `Plugin 'x?x?x?x/x?x?x?x'`
- Run in nvim `:source %` to check if the sources are OK and `:PlugInstall` to install the plugins