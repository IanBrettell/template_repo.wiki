# Use `conda`

```bash
conda create -n igv
conda activate igv
conda install -c bioconda igv

bsub -M 50000 -n 16 -XF -Is bash
conda activate igv
igv
```

# Build container

## Definition file

```singularity
Bootstrap: docker
From: biocontainers/igv:2.9.3--0
Registry: quay.io
```

## Build

```bash
singularity build \
    --remote \
    ../sing_conts/igv_2.9.3.sif \
    envs/igv_2.9.3.def
```

# Run

```bash
bsub -M 50000 -n 16 -Is -XF "singularity shell ../sing_conts/igv_2.9.3.sif" 
/usr/local/bin/igv 
```