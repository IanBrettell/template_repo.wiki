## Handy alias

From here: https://stackoverflow.com/questions/21552157/git-alias-to-chain-add-commit-pull-push

```bash
git config --global alias.commitall '!func(){ git add . && git commit -aqm "$1" &&
    git pull -q --no-progress && git push -q; }; func'
```

Or with different `git add`
```bash
git config --global alias.commitall '!func(){ git add -A && git commit -aqm "$1" &&
    git pull -q --no-progress && git push -q; }; func'
```

Then to run:
```bash
git commitall "message goes here"
```

## Get all config settings
```bash
git config --list
```

## Undo commits

```bash
git rebase -i HEAD~4
```