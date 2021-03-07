## Singularity definition

```singularity
BootStrap: docker
From: rocker/tidyverse:latest

%post
    # Update
    apt update

    # Install linux libraries
    apt-get -y install libzstd-dev libwebp-dev libtiff5-dev libmagick++-dev

    # Install R packages
    R --slave -e 'install.packages(c("ijtiff", "magick", "BiocManager"), repos="https://cloud.r-project.org/")'

    # Install Bioconductor packages
    R --slave -e 'BiocManager::install("EBImage")'
```

## Build container

```bash
singularity build \
    --remote ../sing_conts/baseR.sif \
    envs/20210306_baseR.def
```

## Run container in shell on EBI cluster

```bash
module load singularity

bsub -XF -Is "singularity shell ../sing_conts/baseR.sif"
```

## Tiffs

```r
# Read specific frames
tif = ijtiff::read_tif(snakemake@input[[1]],
                       frames = snakemake@params[["start"]]:snakemake@params[["end"]])

# Write file
ijtiff::write_tif(tif, snakemake@output[[1]])
```