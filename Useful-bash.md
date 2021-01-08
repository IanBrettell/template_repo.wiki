# Aliases

`alias ll='ls -lh'`

`alias int='bsub -M 20000 -Is bash'`

## Better version: e.g. `int 30 4`
```
int() {
  bsub -M $(($1 * 1024)) -n "$2" -XF -Is "$SHELL"
}
```

```
mkcd () {
  mkdir "$1"
  cd "$1"
}
```
## For setting the date on outputs:

```
date_today=$(date +'%Y%m%d')
```