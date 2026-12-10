# rex-lazygit

Run `rex do lazygit` in a Rex terminal to open LazyGit in a new pane to the
right of the current one. Focus moves to LazyGit. Press `q` to return.

The action uses the working directory of the source pane's foreground process.
Inside a Git worktree it opens the worktree root. Outside Git it starts LazyGit
in the current directory. `rex do lazygit_here` is an alias.

## Setup

Install Rex, Git and LazyGit on the host running the terminal. Place this
checkout at `~/ghq/github.com/nwiizo/rex-lazygit`, or adjust the path below.
Load the plugin in `~/.config/rex/init.lua`.

```lua
dofile(os.getenv("HOME") .. "/ghq/github.com/nwiizo/rex-lazygit/lazygit.lua")
```

Run `rex config check` and `rex config reload`. From the source pane,
press `Ctrl+Q`, release it, then press `g`. The dotfiles loader passes the
shared Rex prefix to the plugin. Edit [lazygit.lua](lazygit.lua) to change
the second key or the split placement.
