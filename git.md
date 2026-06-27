# Git

## combining commits

1. start a rebase `git rebase -i HEAD~n`
2. pick the commit you want to keep, squash the ones you want to go away. Squashing will merge the commit with the first picked above it.
3. `git rebase --continue`


