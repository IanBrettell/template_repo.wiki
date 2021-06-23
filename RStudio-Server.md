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


# Progress on Codon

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
bsub -Is """
singularity exec --bind /hps/software/users/birney/ian/rstudio_db:/var/lib/rstudio-server \
                 --bind /hps/software/users/birney/ian/tmp:/tmp \
                 --bind /hps/software/users/birney/ian/run:/run \
                 --bind /hps/software/users/birney/ian:/ \
                 containers/rocker_rstudio_4.1.0.sif rserver \
                     --www-port=8787 \
                     --server-working-dir=hps/software/users/birney/ian
"""

bsub -Is """
singularity shell --bind /hps/software/users/birney/ian/rstudio_db:/var/lib/rstudio-server \
                 --bind /hps/software/users/birney/ian/tmp:/tmp \
                 --bind /hps/software/users/birney/ian/run:/run \
                 containers/rocker_rstudio_4.1.0.sif
"""

# Then run rserver, setting path of config file containing library path
rserver \
    --rsession-config-file /hps/software/users/birney/ian/repos/pilot_paper/envs/rstudio_server/rsession.conf
```

Where `/hps/software/users/birney/ian/repos/pilot_paper/envs/rstudio_server/rsession.conf` contains, e.g.:

```
r-libs-user=/hps/software/users/birney/ian/software/pilot_paper/R
```

## 4. Take note of which node jupyter is running on

e.g. `hl-codon-44-04`

## 5. Open a new terminal and create the tunnel

```bash
ssh -L 8787:hl-codon-44-04:8787 proxy-codon
```

## 6. Open RStudio Server

http://localhost:8787/

Current error:


Question on port issue: https://stackoverflow.com/questions/18705453/ssh-l-connection-successful-but-localhost-port-forwarding-not-working-channel