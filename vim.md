# vimrc
- Create/copy global config file for vim: `install -D /etc/vim/vimrc ~/.vimrc`
# Configuration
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
- Use a theme: https://github.com/vim-airline/vim-airline-themes#using-a-theme