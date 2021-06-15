# EBI

## Leah

1. ssh to EBI

```bash
ssh -o proxycommand="ssh ayang@ligate.ebi.ac.uk proxy %h" ayang@noah-login-01 -L 8787:localhost:8787
# Adapted
ssh -o proxycommand="ssh -p 2244 brettell@ligate.ebi.ac.uk proxy %h" brettell@noah-login-01 -L 8787:localhost:8787
```

1. Start screen

    1. Submit a job to start rstudio in interactive mode

```bash
bsub -M 4096 -Is "singularity exec docker://rocker/rstudio:latest rserver --www-address=127.0.0.1"
```
    1. Take note of the node (e.g. hx-noah-20-01) where the job is running

1. Start another pane in screen.

    a. ssh to the node where the job is running, with port forwarding
```bash
ssh -L 8787:localhost:8787 hx-noah-20-01
```

    b. Access RStudio Server by opening a web browser and entering the specified port, e.g. "127.0.0.1:8787/"

4. Once finished, close the web browser and kill the interactive job.