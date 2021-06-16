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


## Progress

In `~/.ssh/config`:
```bash
Host codon_rserver
    Hostname codon-login.ebi.ac.uk
    User brettell
    ProxyJump ligate.ebi.ac.uk:2244
    IdentityFile ~/.ssh/ebi_rsa
    ProxyCommand ssh codon nc %h %p
    DynamicForward 8877
    ServerAliveInterval 10
```

### Log on to cluster

```bash
ssh codon_rserver -L 8787:localhost:8787
```

### Download container

```bash
homesft
module load singularity-3.7.0-gcc-9.3.0-dp5ffrp
singularity build --remote containers/rocker_rstudio_4.1.0.sif docker://rocker/rstudio:4.1.0
```

### Start interactive job

With guidance from https://community.rstudio.com/t/permission-error-when-running-rstudio-inside-a-singularity-instance-resolved/100161

Which suggests binding an address outside the container to `/var/lib/rstudio-server`, e.g. `$RSTUDIO_DB:/var/lib/rstudio-server`
```bash
bsub -Is bash
bsub -M 4096 -m hl-codon-33-01 -Is "singularity exec --bind /hps/software/users/birney/ian/rstudio_db:/var/lib/rstudio-server containers/rocker_rstudio_4.1.0.sif rserver --www-address=127.0.0.1 --www-port=8787"
```

### Copy node and paste as Hostname in `~/.ssh/config`:

```bash
Host codon_rserver_in
    Hostname hl-codon-33-01
    User brettell
#    ProxyJump ligate.ebi.ac.uk:2244
    IdentityFile ~/.ssh/ebi_rsa
    ProxyCommand ssh codon nc %h %p
    DynamicForward 8877
    ServerAliveInterval 10
```

Where:

    - %h will be substituted by the host name to connect
    - %p will be substituted by the port


### Open new window and run

```bash
ssh -v -NL 8787:localhost:8787 codon_rserver_in
# or
ssh -v -NL :8787:127.0.0.1:8787 codon nc brettell@hl-codon-33-01
```

Question on port issue: https://stackoverflow.com/questions/18705453/ssh-l-connection-successful-but-localhost-port-forwarding-not-working-channel