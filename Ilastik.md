## Run interactivate session on EBI cluster

```bash
homehps
cd panel_1
bsub -M 50000 -n 16 -Is -XF "singularity run sing_conts/ilastik_local.simg"
/nfs/software/birney/ilastik-1.3.3-Linux/run_ilastik.sh
```