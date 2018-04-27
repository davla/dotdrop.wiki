This page contains user-provided tricks to improve the use of dotdrop

# Improve git integration

Provided by [ReekyMarko](https://github.com/ReekyMarko)

To make working with updating your dotfiles between multiple hosts easier, you can add these aliases to your zshrc or bashrc. Then you can just run dotsync whenever you want to push to or pull from your dotfile repository. After adding these aliases, you can also use the dotdrop command from anywhere.

```
# Your dotdrop git repository location
export DOTREPO="/path/to/your/dotdrop/repo"

alias dotdrop="$DOTREPO/dotdrop.sh"
alias dotgit="git -C $DOTREPO"
alias dotsync="dotgit pull && dotgit add -A && dotgit commit && dotgit push && dotdrop install"
```