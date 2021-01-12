## Handy alias

From here: https://stackoverflow.com/questions/21552157/git-alias-to-chain-add-commit-pull-push

```
git config --global alias.commitall '!func(){ git add . && git commit -aqm "$1" &&
    git pull -q --no-progress && git push -q; }; func'
```
Then to run:
```
git commitall "message goes here"
```

## Undo commits

```
git rebase -i HEAD~4
```