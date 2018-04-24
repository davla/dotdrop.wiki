This page contains user-provided tricks to improve the use of dotdrop

# Improve git integration

Provided by [ReekyMarko](https://github.com/ReekyMarko)

```
alias dotdrop='~/git/dotfiles/dotdrop.sh'
alias dotgit='git -C ~/git/dotfiles'
alias dotsync='dotgit pull; dotgit add -A; dotgit commit; dotgit push; dotdrop install'
```