## `SURVIVOR`

SV toolset

[https://github.com/fritzsedlazeck/SURVIVOR](https://github.com/fritzsedlazeck/SURVIVOR)

Build Singularity container

```bash
# On EBI cluster
module load singularity

singularity build \
  --remote sing_conts/survivor.sif \
  mikk_genome/envs/survivor/20210217_survivor.def
```

## `SViper`

Polish long-read SVs with short reads

[https://github.com/smehringer/SViper](https://github.com/smehringer/SViper)

```bash
# On EBI cluster
module load singularity

singularity build \
  --remote sing_conts/sviper.sif \
  mikk_genome/envs/sviper/20210204_sviper.def
```

