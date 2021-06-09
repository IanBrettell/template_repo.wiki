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

```bash
# On local
tmux new -s snakemake
ssh codon
tmux new -s snakemake-codon

# Then hit Ctrl+b once to activate local parent tmux, twice to activate codon child tmux
# e.g. Ctrl + b, Ctrl + b, then d to detach from codon tmux
```