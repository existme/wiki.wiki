# Fixing iterm2 problems

## Fix ctrl+r to be binded to zsh history search
To fix that, add a new key binding for <kbd>command</kbd> + <kbd>r</kbd> and set it to
`Send Hex`, then in the value field write `0x18 0x72`.
