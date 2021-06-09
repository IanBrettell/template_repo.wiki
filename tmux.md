## Activate `tmux`

```{bash}
tmux new -s session_name
```

## Other handy code

```{bash}
# list sessions
tmux ls
# attach to session
tmux attach -t session_name
# kill session 
tmux kill-session -t session_name
# detach from session
Ctrl+b d
```

## For snakemake 

Set hostname to specfic login node in `~/.ssh/config` file:

```
Host codon_tmux
    Hostname hl-codon-21-01
    User brettell
    ProxyJump ligate.ebi.ac.uk:2244
    IdentityFile ~/.ssh/ebi_rsa
    DynamicForward 8877
    ForwardX11 yes
    ForwardX11Trusted yes
    ServerAliveInterval 10
```

Then login to that node and start a session

```bash
# On local
ssh codon_tmux
tmux new -s snakemake-codon
# To re-attach
tmux attach -t snakemake-codon
```

Then hit Ctrl+b once to activate local parent tmux, twice to activate codon child tmux
e.g. Ctrl + b, Ctrl + b, then d to detach from codon tmux
