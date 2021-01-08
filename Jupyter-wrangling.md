# Setup

### On local, add the following to the config file: ~/.ssh/config
```
Host ebi_jnb_in
    Hostname hx-noah-13-06
    User brettell
    IdentityFile ~/.ssh/ebi_rsa
    ProxyCommand ssh ebi nc %h %p
    DynamicForward 8877
```

### Log on to cluster and change working directory
```
ssh ebi
homehps
```

### Activate tmux
```
tmux new -s jupyter
```

### Ask for node
```
bsub -M 20000 -R 'rusage[mem=20000]' -n 12 -m hx-noah-13-06 -Is bash
```

Is -R necessary? This may be better:
```
bsub -M 50000 -n 12 -m hx-noah-13-06 -Is bash
```

### Activate base conda environment

Note that Jupyter Lab has already been installed in this environment, based on instructions here: [https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html)

```
conda activate
```

### Start Jupyter in headless mode
```
jupyter lab --no-browser --port=8324
```

### Open a new terminal and run
```
ssh -v -NL 8324:localhost:8324 ebi_jnb_in
```

Finally, copy and paste the URL in the tmux window into your browser – Jupyter should open!

# Other `tmux` commands

### list sessions
```
tmux ls
```

### attach to session
```
tmux attach -t session_name
```

### kill session 
```
tmux kill-session -t session_name
```

### detach from session
```
Ctrl+b d
```