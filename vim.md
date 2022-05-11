# Installation
- sudo apt `install vim vim-gtk3 vim-airline`
# Usage
### vimrc
- Create/copy global config file for vim: `install -D /etc/vim/vimrc ~/.vimrc` <br/> 
Check [HERE](https://github.com/G4NST3/GNU-Linux/blob/main/home/%24USER/.vimrc) my configuration file
### Configuration
- Uncoment in `~/.vimrc` or add if not:
```
syntax on 
syntax on
set showcmd
set incsearch
set mouse=a
```
- Add to `~/.vimrc`:
```
set clipboard=unnamedplus
filetype plugin on
set number
set hlsearch
colorscheme torte
let g:powerline_pycmd="py3"
set laststatus=2
```
# vim airline
### vim airline GitHub
- https://github.com/vim-airline/vim-airline
### Use a theme
- Add to `~/.vimrc`: `let g:airline_theme='powerlineish'`
- More info at https://github.com/vim-airline/vim-airline-themes#using-a-theme
### Integrating with powerline fonts
- Add to `~/.vimrc`: `g:airline_powerline_fonts = 1`
- More info at https://github.com/vim-airline/vim-airline#integrating-with-powerline-fonts
### Enable Smarter Tab (top tab bar)
- Add to `~/.vimrc`: `let g:airline#extensions#tabline#enabled = 1`
- More info at https://github.com/vim-airline/vim-airline#smarter-tab-line
# awesome-vim
- https://github.com/akrawchyk/awesome-vim
# vim-plug
- vim-plug GitHub: https://github.com/junegunn/vim-plug
- To install new plugins visit: https://vimawesome.com or/and https://github.com/topics/vim-plugins
- Search for the plug and copy it to `~/.vimrc` like: `Plug 'x?x?x?x/x?x?x?x'` NOT-> `Plugin 'x?x?x?x/x?x?x?x'`
- Run in vim or nvim `:sorce %` to check if the sources are OK and `:PlugInstall` to install the plugs

https://vimawesome.com/plugin/powerline-fonts

https://vimawesome.com/plugin/vim-airline-superman

https://vimawesome.com/plugin/vim-airline-themes



