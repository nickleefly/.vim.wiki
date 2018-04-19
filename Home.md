Welcome to the .vim wiki!

h2. Shortcuts

* `let mapleader=","` leader is `,`
* `<Leader>pres` presentation
* `<Leader>pref` coding
* `gcc` comment out code/uncomment code
* Leader key map
```
map <Leader>z :ZoomWin<CR>

" Edit user .vimrc
map <Leader>rc :e ~/.vimrc<CR>

" split
nnoremap <leader>h :split<enter>
nnoremap <leader>v :vsplit<enter>

" Open/close tagbar with \b
nmap <silent> <leader>tb :TagbarToggle<CR>
```
* CtrlP
```
nmap <Leader>r :CtrlPMRU<CR>
nmap <Leader>b :CtrlPBuffer<CR>
nmap <Leader>f :CtrlP<CR>
nmap <Leader>l :CtrlPLine<CR>
nmap <Leader>t :CtrlPTag<CR>
```
* Undotree
`nnoremap U :UndotreeToggle<cr>`

h2. Snippets

* `c` console.log
* `ce` console.error
* `fi` for loop `for (var ${1:i} = 0;  < ${2:array}.length; ++)`
* `r` require `var ${1:var} = require('${2:module}')${3};`