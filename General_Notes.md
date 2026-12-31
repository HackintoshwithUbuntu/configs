## General Things
- Open System Settings → Keyboard → Keyboard Shortcuts… → Mission Control, uncheck ctrl+arrow
- I generally liked ghostty in my testing, couldn't test iterm2 as its macos only. Others had little things that annoyed me, though the electron editors were nice (but slow)

## Iterm2
- Not sure, iterm itself looks good, tmux integration, seemingly sane shortcuts, if the below things work it could be a winner
- Fix the Alt key: Go to Settings → Profiles → Keys → General and set Left Option Key to Esc+.
- Stop Home/End from scrolling the window: In the same Keys → General pane, uncheck "Page up, page down, home and end scroll outside interactive apps" (or add custom mappings under Key Mappings for Home → Send Hex Code 0x01 and End → 0x05).
- Add Ctrl+Shift+C / Ctrl+Shift+V: Under Settings → Profiles → Keys → Key Bindings, click +, record Ctrl+Shift+C, set Action to Select Menu Item..., and enter Copy (repeat with Ctrl+Shift+V for Paste)
#### Notes from docker-osx
- `plutil -p ~/Library/Preferences/com.googlecode.iterm2.plist` to view config
- Transparency controls in Settings → Profiles → Window
- Above notes seem good, just change to dark mode. I mostly liked bar below point
- Iterm won't let you bypass the mouse reporting with shift, you must use option (alt on windows keyboard)
  - Not ideal, but given it seems go be good enough everywhere else I can live with it (just add config to this repo)

## Wezterm
- Hopefully looks ok on mac
- Lua extensions
- Not sure if on mac linux copy/paste is binded by default
- Probably also need the option as left fix

## Kitty
- Copy paste mapped to linux versions out of the box
- Why is vertical tabs so much harder than it should be
- macos_option_as_alt left

# Alacritty
- Notes similar to kitty but it lacks its own tabs (they say just use tmux)

## Ghostty 
- Has issues with home/end in apps like tmux or vim, due to how apple translates home/end at some function level
- AI said this would fix but I doubt it (untested as wasn't working in my vm - no metal as we don't have gpu)
```
keybind = home=text:\x1b[H
keybind = end=text:\x1b[F
keybind = ctrl+shift+c=copy_to_clipboard
keybind = ctrl+shift+v=paste_from_clipboard
keybind = ctrl+shift+t=new_tab
keybind = ctrl+shift+w=close_surface
```

## Others
- Contour (seemed vim focussed)  
- Rio
- Tabby
- Hyper by Vercel (ok now unmaintained)
- Konsole (it actually does have mac builds, use KDE CDN cii-builds link)

## zshrc
```bash
# Keep standard Emacs-style line editing even if $EDITOR is set to vim/nvim
bindkey -e

# Home / End (covers normal mode, application mode, and legacy/rxvt codes)
bindkey '^[[H'  beginning-of-line
bindkey '^[OH'  beginning-of-line
bindkey '^[[1~' beginning-of-line

bindkey '^[[F'  end-of-line
bindkey '^[OF'  end-of-line
bindkey '^[[4~' end-of-line

# Delete / Insert
bindkey '^[[3~' delete-char
bindkey '^[[2~' overwrite-mode

# Ctrl+Left / Ctrl+Right (xterm standard + Terminal.app fallback)
bindkey '^[[1;5D' backward-word
bindkey '^[[1;5C' forward-word
bindkey '^[[5D'   backward-word
bindkey '^[[5C'   forward-word
# So that doesn't jump over paths
autoload -U select-word-style
select-word-style bash

# Ctrl+Delete (delete word forward)
bindkey '^[[3;5~' kill-word

# Optional: Option+Left / Option+Right (handy when using the Mac's built-in keyboard)
bindkey '^[[1;3D' backward-word
bindkey '^[[1;3C' forward-word
```

## VS Code
- Use https://marketplace.visualstudio.com/items?itemName=smcpeak.default-keys-windows
To get ctrl+left/right to work in terminal
```json
[
  {
    "key":     "ctrl+left",
    "command": "workbench.action.terminal.sendSequence",
    "args":    { "text": "\u001bb" },
    "when":    "terminalFocus"
  },
  {
    "key":     "ctrl+right",
    "command": "workbench.action.terminal.sendSequence",
    "args":    { "text": "\u001bf" },
    "when":    "terminalFocus"
  },
]
```
Home and end in terminal (may need some adjustment or not need at all)
```json
[
  {
    "key":     "home",
    "command": "workbench.action.terminal.sendSequence",
    "args":    { "text": "\u0001" },
    "when":    "terminalFocus"
  },
  {
    "key":     "end",
    "command": "workbench.action.terminal.sendSequence",
    "args":    { "text": "\u0005" },
    "when":    "terminalFocus"
  }
]
```

## Linux stuff
- On first install zsh tries to set itself up but bash can export the `$FPATH` env variable, instead to start zsh the first time use `env -u FPATH zsh`
- Starship tries to be minimal in what is included out of the box. P10k runs a git daemon in the background so can show you things like git stash count and wip commits, starship does not and requires you to make a custom module for it. Custom modules also slow down starship
- Konsole with zsh helps to disable Profile Settings -> General -> Semantic Integration -> Alternating bars to remove annoying bars [src](https://www.reddit.com/r/kde/comments/196ovc9/what_are_these_bars_on_the_left_of_some_prompts/)
- The starship git information is much weaker than p10k, mostly because starship runs `git status` and other commands each time you run a prompt while p10k has its own background daemon constantly updating. This also means that upgrading starship to match p10k can introduce lag on large repos if git status is slow, I have included a config that matches the git stuff but in line with sticking with defaults, if wanting to use starship just stick with the defaults it gives. Wip is a custom module as starship doesn't have a native way to do it
```toml
# Optional: clean p10k-style layout
# (Remove modules you don't want, or keep $all to preserve defaults)
format = """
$directory\
$git_branch\
$git_commit\
${custom.git_wip}\
$git_state\
$git_status\
$git_metrics\
$all\
$character"""

[git_branch]
symbol = ''              # or '\uf126 ' if you use a Nerd Font
style = 'green'
only_attached = true     # Let git_commit handle detached HEAD with @hash
truncation_length = 32   # Matches p10k's branch shortening
truncation_symbol = '…'
# Note: adding (:$remote_branch) will show `main:main` when names match
format = '[$symbol$branch]($style) '

[git_commit]
commit_hash_length = 8
only_detached = true
tag_disabled = false
tag_symbol = '#'
style = 'green'
format = '[@$hash$tag]($style) '

[git_state]
style = 'bold red'
format = '([$state( $progress_current/$progress_total)]($style) )'
rebase = 'rebase'
merge = 'merge'
revert = 'revert'
cherry_pick = 'cherry-pick'
bisect = 'bisect'
am = 'am'
am_or_rebase = 'am/rebase'

[git_status]
# Matches p10k's order: behind/ahead, stash, conflict, staged, unstaged, untracked
format = '($ahead_behind$stashed$conflicted$staged$modified$deleted$renamed$typechanged$untracked)'
up_to_date = ''
behind = '[⇣${count}](green) '
ahead = '[⇡${count}](green) '
diverged = '[⇣${behind_count}⇡${ahead_count}](green) '
stashed = '[*${count}](green) '
conflicted = '[~${count}](bold red) '
staged = '[+${count}](yellow) '
modified = '[!${count}](yellow) '
deleted = '[✘${count}](yellow) '
renamed = '[»${count}](yellow) '
typechanged = '[⇄${count}](yellow) '
untracked = '[?${count}](blue) '

[custom.git_wip]
# Overhead is minimal as only scans last commit, also the text is very small so -i isn't an issue
require_repo = true
when = '''git show -s --format=%s HEAD 2>/dev/null | grep -Eiq '(^|[^[:alnum:]])(wip|WIP)([^[:alnum:]]|$)' '''
symbol = 'wip'
style = 'yellow'   # or '178' for p10k's exact yellow
format = '[$symbol]($style) '
```
