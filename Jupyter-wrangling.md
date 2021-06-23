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

# Codon

## 1. Configure `~/.ssh/config`

Add this:

```
Host proxy-codon
    Hostname codon-login.ebi.ac.uk
    ProxyJump ligate.ebi.ac.uk:2244
    ProxyCommand ssh ligate.ebi.ac.uk proxy %h
```

## 2. Access the cluster

```bash
ssh proxy-codon
```

## 3. Start interactive job

```bash
bsub -M 20000 -R rusage[mem=8192] -Is bash
```

## 4. Start jupyter server

```bash
jupyter-lab --no-browser --ip=0.0.0.0 --port=9000
```

## 5. Take note of which node jupyter is running on

e.g. `hl-codon-44-04`

## 6. Open a new terminal and create the tunnel

```bash
ssh -L 1111:hl-codon-44-04:9000 proxy-codon
```

## 7. Open Jupyter

http://localhost:1111/