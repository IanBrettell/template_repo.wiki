## Load singularity

```bash
# Codon
## NOTE: can only be loaded on login node
module load singularity-3.7.0-gcc-9.3.0-dp5ffrp
```

## Get auth key to remote build

```bash
singularity remote login
```

## Remote build

```bash
# Codon
singularity build \
  --remote ../../containers/r-base_4.0.5.sif \
  envs/r-base_4.0.5.def

# EBI
singularity build \
  --remote ../sing_conts/sviper.sif \
  envs/sviper/20210204_sviper.def
```

## Run Singularity shell on EBI cluster

### Interactive

```bash
module load singularity
# Pull from local
bsub -M 30000 -n 4 -Is "singularity shell ../sing_conts/sviper.sif"
# Pull from Sylabs Cloud
bsub -Is "singularity shell library://ian_brettell/remote-builds/rb-601be58f9a193de1c6105e37"
```

### Submit script
```bash
bsub \
  -M 30000 \
  -n 4 \
  -o ../log/20210212_sviper_$sample.out \
  -e ../log/20210212_sviper_$sample.err \
  """
  singularity exec $container \
    sviper \
      --candidate-vcf $ont_vcf \
      --short-read-bam $ill_bam \
      --long-read-bam $ont_bam \
      --reference $ref \
      --output-prefix $out_dir/$sample
  """
```

## Template `.def` file

### Specify registry

```
Bootstrap: docker
From: hpc/julia:v2.4.1
Registry: nvcr.io
```

### Add path to executable
```
%environment
    PATH=$PATH:/SViper/build/
```

```
Bootstrap: docker
From: nvidia/cuda:10.0-runtime-ubuntu18.04

%environment
    export LC_ALL="en_US.UTF-8"
    export LC_CTYPE="en_US.UTF-8"
    export PATH="/opt/conda/bin:$PATH"
    export PATH="/opt/conda/envs/idtrackerai/bin:$PATH"

%post
    apt-get update && apt-get -y upgrade
    apt-get -y install \
      build-essential \
      wget \
      bzip2 \
      ca-certificates \
      libglib2.0-0 \
      libxext6 \
      libsm6 \
      libxrender1 \
      git \
      locales \
      curl
    rm -rf /var/lib/apt/lists/*
    apt-get clean

    # Set locale

    locale-gen en_US.UTF-8

    # Install libnvidia-container

    DIST=$(. /etc/os-release; echo $ID$VERSION_ID)
    curl -s -L https://nvidia.github.io/libnvidia-container/gpgkey | \
      apt-key add -
    curl -s -L https://nvidia.github.io/libnvidia-container/$DIST/libnvidia-container.list | \
      tee /etc/apt/sources.list.d/libnvidia-container.list
    apt-get update

    apt-get -y install libnvidia-container1 \
      libnvidia-container-tools

    # Install Miniconda

    wget -c https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
    /bin/bash Miniconda3-latest-Linux-x86_64.sh -bfp /opt/conda
    export PATH="/opt/conda/bin:$PATH"
    # Conda configuration of channels from .condarc file
    conda config --file /.condarc --add channels defaults
    conda config --file /.condarc --add channels conda-forge
    conda update conda

    # Activate env and install dependencies

    . /opt/conda/etc/profile.d/conda.sh
    conda create -n idtrackerai python=3.6
    conda activate idtrackerai
    pip install idtrackerai==3.0.24
    conda install tensorflow-gpu=1.13

    echo ". /opt/conda/etc/profile.d/conda.sh" >> $SINGULARITY_ENVIRONMENT
    echo ". activate idtrackerai" >> $SINGULARITY_ENVIRONMENT
```

# Install `R` packages

From here: [https://rviews.rstudio.com/2017/03/29/r-and-singularity/](https://rviews.rstudio.com/2017/03/29/r-and-singularity/)

```singularity
%post
    R --slave -e 'install.packages("devtools", repos="https://cloud.r-project.org/")'
    R --slave -e 'devtools::install_github("rstudio/tensorflow")'
```

# Recipes

* **R**: <https://github.com/brettellebi/human_traits_fst/blob/master/envs/r-base_4.0.5.def>
* **Rocker (with extra packages)**: <https://github.com/brettellebi/human_traits_fst/blob/master/code/snakemake/20210625/workflow/envs/r_4.1.0/r_4.1.0.def>
* **Rocker with karyoploteR**: <https://github.com/brettellebi/mikk_genome/blob/master/code/snakemake/nucleotide_diversity/workflow/envs/R_4.1.0.def>
* **bcftools**: <https://github.com/brettellebi/mikk_genome/blob/master/envs/bcftools_1.9.def>
* **Picard**: <https://github.com/brettellebi/human_traits_fst/blob/master/envs/picard_2.25.2.def>