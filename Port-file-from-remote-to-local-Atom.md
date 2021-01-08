# 1. Setup

## Install `rmate` on remote

Instructions here: https://github.com/sclukey/rmate-python
```
pip install rmate
```

## Install `remote-atom` on Atom
Package site here: https://atom.io/packages/remote-atom

Use the Atom package manager by going to "Settings > Install" and searching for remote-atom.

# 2. Adjust config file

Add following line to `~/.ssh/config` on local:
```
Host *
    RemoteForward 52698 localhost:52698
```

# 3. Open file

Open Atom, go to "Packages -> Remote Atom", and click Start Server.

On your local, open an ssh connection to the remote server with remote port forwarded:
```
ssh -R 52698:localhost:52698 brettell@ebi
```

Then open the file on the remote server:
```
rmate test.txt
```

The file should open in Atom on your local!