## chatgpt

* https://github.com/jackMort/ChatGPT.nvim

## folding

* https://github.com/pseewald/vim-anyfold
* https://vim.fandom.com/wiki/Folding#Opening_and_closing_folds

```
zf#j creates a fold from the cursor down # lines.
zf/string creates a fold from the cursor to string.
zj moves the cursor to the next fold.
zk moves the cursor to the previous fold.
zo opens a fold at the cursor.
zO opens all folds at the cursor.
zm increases the foldlevel by one.
zM closes all open folds.
zr decreases the foldlevel by one.
zR decreases the foldlevel to zero — all folds will be open.
zd deletes the fold at the cursor.
zE deletes all folds.
[z move to start of open fold.
]z move to end of open fold.
```

## motion multiline edit

```
vip
:s/\(\w.*\)/data[0] = "\1";
move to number then V go up to second row
then do g C-a to increase number
in tmux do g C-a a if you are using C-a as prefix
```

## mupdf

```
map <leader>pdf 0yi" :!mupdf <C-R>" & disown <CR><CR>
```
