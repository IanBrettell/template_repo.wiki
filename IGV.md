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

#