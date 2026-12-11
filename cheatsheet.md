# Neovim cheatsheet (`<leader>?` to open, `:q` to close)

`<leader>` = Space. Forgot a key? `<leader>sk` searches every keymap.

## Updates

| Command             | Does                                                         |
| ------------------- | ------------------------------------------------------------ |
| `:packupdate`       | Update plugins: review, `:w` to apply, `:q` to cancel         |
| `:MasonToolsUpdate` | Update LSP servers and formatters                             |
| `:TSUpdate`         | Update treesitter parsers                                     |
| `:restart`          | Restart Neovim, keeping open files                            |
| `:checkhealth`      | Find what is broken                                           |

Then commit `nvim-pack-lock.json`. To undo a plugin update:
`git checkout HEAD -- nvim-pack-lock.json`, `:restart`, `:packupdate ++offline ++lockfile`.

## The grammar: `[count] operator [count] motion`

An **operator** says what to do, a **motion** or **text object** says on what,
a **count** says how many times. Learn the pieces, not the combinations.

| Operators | | Motions | | Text objects (`i` inside, `a` around) | |
| --- | --- | --- | --- | --- | --- |
| `d` | delete | `w` `b` `e` | word forward, back, end | `iw` `aw` | word |
| `c` | change (delete + insert) | `$` `0` `^` | end, start, first char of line | `i"` `a'` | quotes |
| `y` | yank (copy) | `f x` `t x` | to / before next `x` | `i)` `i}` `i]` | brackets (`b` = any) |
| `>` `<` | indent, dedent | `gg` `G` | top, bottom of file | `ip` | paragraph |
| `gc` | comment | `}` `{` | next, previous empty line | `ia` | function argument |
| `gU` `gu` | upper, lower case | `/foo` | to next match | `it` | inside HTML tag |

Examples: `dw` delete word, `d3w` delete 3 words, `ci"` change inside quotes,
`yap` yank paragraph, `>ip` indent paragraph, `gcip` comment paragraph,
`dt,` delete up to the comma, `c$` change to end of line.
Doubling the operator acts on the line: `dd`, `yy`, `cc`, `>>`, `gcc`.
`.` repeats the last change, `u` undoes, `Ctrl-r` redoes.

## Moving

| Keys                 | Goes to                                         |
| -------------------- | ----------------------------------------------- |
| `[[` / `]]`          | previous / next function (Go, Python, C)        |
| `[m` / `]m`          | previous / next method (Java, C++, Python)      |
| `[{` / `]}`          | start / end of the enclosing `{ }` block        |
| `%`                  | matching bracket                                |
| `gO`                 | pick a function or symbol in the file (LSP)     |
| `Ctrl-d` / `Ctrl-u`  | half page down / up                             |
| `*`                  | next occurrence of the word under the cursor    |
| `Ctrl-o` / `Ctrl-i`  | back / forward in jump history                  |
| `Ctrl-^`             | previous file                                   |
| `''`                 | where you were before the last jump             |

Visual mode, select by syntax: `v` then `an` grows the selection to the parent
node (repeat `an` to reach the whole function), `in` shrinks it.

## Files and search

| Keys               | Does                             |
| ------------------ | -------------------------------- |
| `<leader>sf`       | find file                        |
| `<leader>sg`       | grep in the project              |
| `<leader>sw`       | grep the word under the cursor   |
| `<leader><leader>` | open buffers                     |
| `<leader>s.`       | recent files                     |
| `<leader>sr`       | resume last search               |
| `<leader>a` / `<leader>e` | harpoon: pin file / list pinned files |

## Windows

`:vs` split, `Ctrl-h/j/k/l` move between windows, `Ctrl-w q` close,
`Ctrl-w o` keep only this one. `Esc Esc` leaves terminal mode.

## Code (LSP)

| Keys            | Does                                    |
| --------------- | --------------------------------------- |
| `K`             | documentation                           |
| `grd`           | go to definition                        |
| `grr`           | references                              |
| `gri`           | implementations                         |
| `grn`           | rename                                  |
| `gra`           | code action (fix, import...)            |
| `[d` / `]d`     | previous / next diagnostic              |
| `Ctrl-w d`      | show the diagnostic under the cursor    |
| `<leader>sd`    | all diagnostics                         |

Completion: `Ctrl-Space` open, `Ctrl-n` / `Ctrl-p` move, `Ctrl-y` accept.
Surround: `saiw)` add `()` around a word, `sd"` delete quotes, `sr"'` replace.

## Git and debug

`]c` / `[c` next / previous change, `<leader>hp` preview it, `<leader>hr` revert it,
`<leader>hb` blame line.
Debug: `<leader>b` breakpoint, `F5` start / continue, `F2` step over, `F1` step into.
