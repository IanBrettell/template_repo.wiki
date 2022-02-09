## Room

A309-08

## Directory locations

You can only edit files from the login nodes in the software directory, so that's where the repos go...

## Copying from FTP to Codon

```bash
# Create an interactive job where you can see the FTP sites
bsub -q datamover_debug -Is bash
# Copy from FTP to Codon
bsub -o /dev/null -q datamover "cp -r /nfs/ftp/private/indigene_ftp/upload/behaviour/transfer/20191111_panel_1/all_to_analyse/ ian_panel/"
```

## Memory limits

* Keep to 20TB on `/nfs/research/birney/users/ian/`
* Keep to 20GB on `/hps/software/users/birney/ian/`

### Locations

```bash
# Repositories
/hps/software/users/birney/ian/repos/
# Software
/hps/nobackup/birney/users/ian/software/
# Long-term data storage
/nfs/research/birney/users/ian/
```

## Useful Codon commands

```bash
# shows all jobs running
busers
# shows all queues
bqueues
```

## GPU

```
bsub -q gpu -gpu "num=1:gmem=1000" -Is bash
```

## GUI

```
bsub -M 20000 -q gui -Is bash
```

## Big memory jobs

```
bsub -M 20000 -q bigmem -Is bash
```
```