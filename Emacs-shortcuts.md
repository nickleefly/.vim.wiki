## emacs 
* http://mally.stanford.edu/~sr/computing/emacs.html
* http://web.physics.ucsb.edu/~pcs/apps/editors/emacs-basics.html
* http://www.ast.cam.ac.uk/~vasily/idl/emacs_commands_list.html
* https://www.cs.duke.edu/courses/fall00/cps100/emacs.html
* http://orgmode.org/worg/org-tutorials/org4beginners.html
* https://ccrma.stanford.edu/guides/package/emacs/emacs.html

```
C-x C-c quit
C-g     cancel
M-x     execute command
C-h ?   help
C-h t   tutorial
C-h f   display docs for given function
C-z     suspends Emacs
```

```
C-f	    Move forward one character
C-b	    Move backward one character
M-f	    Move forward one word
M-b         Move back one word
C-p	    Move to previous line
C-n	    Move to next line
C-a	    Move to beginning of line
C-e	    Move to end of line
```
```
C-u number + your command  execute your command number times

M-0 C-k or C-u 0 C-k    delete a line backwards
C-x C-u                 invoke disable command uppercase a region
BACKSPACE               Delete the character before point, or the region if it is active (delete-backward-char).
Delete                  Delete the character after point, or the region if it is active (delete-forward-char).
```

```
C-d         Delete the character after point (delete-char).
C-k         Kill to the end of the line (kill-line).
M-d         Kill forward to the end of the next word (kill-word).
M-DEL       Kill back to the beginning of the previous word (backward-kill-word)
C-x DEL     delete to the beginning of the line
M-^         To join a line with the previous
C-u M-^     To delete the newline at the end of the current line
C-x C-o     Delete blank lines around the current line
```

```
C /, C _ or C-x u       Undo
C-h c, C-h k and C-h K  work for any sort of key sequences
C-h w                   where is
C-u 0 C-l or C-l C-l    bring this line to top of screen
C-x C-f                 Find file
C-x C-s                 Save file
C-x s                   Save some buffers
C-x C-b         List buffers
C-x b           which buffer
C-x C-c         Quit Emacs
C-x 1           Delete all but one window
C-x u           Undo
C-s             incremental search
C-r             incremental search backward
C-M-v           scroll helper window
C-x 0           dismiss this window
C-x 1           one window
C-x 2           split horizontal
C-x 3           split vertical
C-x o           switch cursor to other window
M-%             ask before replacing
M-x replace-string     replace all occurrences of OLD STRING with NEW STRING
M-g g + line number    go to line
```