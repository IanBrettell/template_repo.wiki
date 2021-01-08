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