Welcome to the .vim wiki!

## Shortcuts

### vim builtin

* `zz` - move current line to the middle of the screen
* (Careful with `zz`, if you happen to have Caps Lock on accidentally, you will save and exit vim!)
* `zt` - move current line to the top of the screen
* `zb` - move current line to the bottom of the screen
* `Ctrl-y` Moves screen up one line
* `Ctrl-e` Moves screen down one line
* `Ctrl-u` Moves cursor & screen up ½ page
* `Ctrl-d` Moves cursor & screen down ½ page
* `Ctrl-b` Moves screen up one page, cursor to last line
* `Ctrl-f` Moves screen down one page, cursor to first line
* `Ctrl+o` and `Ctrl+i`, for jumping back and forward

### Plugins
* `let mapleader=","` leader is `,`
* `<Leader>pres` presentation
* `<Leader>pref` coding
* Commentary
Use `gcc` to comment out a line (takes a count), `gc` to comment out the target of a motion (for example, `gcap` to comment out a paragraph), `gc` in visual mode to comment out the selection, and `gc` in operator pending mode to target a comment. You can also use it as a command, either with a range like `:7,17Commentary`, or as part of a `:global` invocation like with `:g/TODO/Commentary`. That's it.

* Leader key map
```
map <Leader>z :ZoomWin<CR>

" Edit user .vimrc
map <Leader>rc :e ~/.vimrc<CR>

" split
nnoremap <leader>h :split<enter>
nnoremap <leader>v :vsplit<enter>
```

* Open/close tagbar with
`nmap <silent> <leader>tb :TagbarToggle<CR>`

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

* FZF
```
nmap <leader><tab> <plug>(fzf-maps-n)
xmap <leader><tab> <plug>(fzf-maps-x)
omap <leader><tab> <plug>(fzf-maps-o)

" Insert mode completion=
imap <c-x><c-k> <plug>(fzf-complete-word)
imap <c-x><c-f> <plug>(fzf-complete-path)
imap <c-x><c-j> <plug>(fzf-complete-file-ag)
imap <c-x><c-l> <plug>(fzf-complete-line)
```
* Expand region

Press + to expand the visual selection and _ to shrink it

* vim Surround
`cs` `cst` `ds` `dst` `ysiw` `yssb` or `yss)`

* Node.vim

`qf`

* vim-fugitive

https://github.com/tpope/vim-fugitive/blob/master/doc/fugitive.txt

* Vim-sneak

`s{char}{char}` `S{char}{char}` `ysz{char}{char}]` `3dz{char}{char}` `gUz{char}{char}`
`<bs>` previous match

* Emmet

`<c-y>,`

* unimpaired

https://github.com/tpope/vim-unimpaired/blob/master/doc/unimpaired.txt

## Snippets

* `c` console.log
* `ce` console.error
* `fi` for loop `for (var ${1:i} = 0;  < ${2:array}.length; ++)`
* `r` require `var ${1:var} = require('${2:module}')${3};`