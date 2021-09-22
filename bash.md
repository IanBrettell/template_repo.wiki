# Export path

```bash
export PATH=$PATH:/usr/local/bin
# Then send to `~/.bash_profile`
echo 'export PATH=$PATH:/usr/local/bin'  >> ~/.bash_profile
```

# Aliases

`alias ll='ls -lh'`

`alias int='bsub -M 20000 -Is bash'`

## Better version: e.g. `int 30 4`
```bash
int() {
  bsub -M $(($1 * 1024)) -n "$2" -XF -Is "$SHELL"
}
```

```bash
mkcd () {
  mkdir "$1"
  cd "$1"
}
```

## For setting the date on outputs:

```bash
date_today=$(date +'%Y%m%d')
```

# Check whether file or directory exists

## File 

```bash
# Exists
if [[ -f <file> ]]; then
    echo "<file> exists on your filesystem."
fi

# Doesn't exist
if [[ ! -f <file> ]]; then
    echo "<file> exists on your filesystem."
fi
```

## Directory

```bash
if [[ -d "$DIRECTORY" ]]
then
    echo "$DIRECTORY exists on your filesystem."
fi
```

# Make directory if it doesn't exist

```bash
mkdir -p foo
```

# Print range of lines

```bash
awk "NR==1,NR==1000" $file
```

# See size of all subdirectories

```bash
du -sh {dir}

# Get total in parent directory
du -hc -d 0
# Where:
# -h human-readable
# -d max-depth
```