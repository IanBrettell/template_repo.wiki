## Run interactivate session on EBI cluster

### New

```bash
# Build container 
module load singularity
singularity build \
  --remote ../sing_conts/Ilastik.sif \
  envs/20210306_Ilastik.def

# Run container on compute node
bsub -M 50000 -n 16 -Is -XF "singularity run ../sing_conts/Ilastik.sif"

# Run Ilastik
/ilastik-release/run_ilastik.sh
```

### Old

```bash
homehps
cd panel_1
bsub -M 50000 -n 16 -Is -XF "singularity run ../sing_conts/ilastik_local.simg"
/nfs/software/birney/ilastik-1.3.3-Linux/run_ilastik.sh
```

## Singularity definition file

```singularity
BootStrap: docker
From: ilastik/ilastik-from-binary:1.4.0b13

%post
    apt-get update
    apt-get install ffmpeg libsm6 libxext6  -y
```

## Snakemake rules

### Probabilities

```python
rule ilastik_probs:
    input:
        "h5_ilastik_colour/{assay}/{sample}_{quadrant}.h5"
    output:
        join(config["ilastik_probs_out_dir"], "{assay}/{sample}_{quadrant}_Probabilities.h5")
    shell:
        "{config[ilastik]} \
          --headless \
          --project={config[ilastik_train_proj]} \
          --readonly \
          --raw_data={input} \
          --export_source=\"Probabilities\" \
          --output_filename_format={output}"
```

### Tracking

```python
rule ilastik_track:
    input:
        raw = "h5_ilastik_colour/{assay}/{sample}_{quadrant}.h5",
        probs = join(config["ilastik_probs_out_dir"], "{assay}/{sample}_{quadrant}_Probabilities.h5")
    params:
        output_file = join(config["ilastik_tracks_out_dir"], "{assay}/{sample}_{quadrant}_CSV-Table.csv")
    output:
        join(config["ilastik_tracks_out_dir"], "{assay}/{sample}_{quadrant}_CSV-Table.csv.csv")
    shell:
        "{config[ilastik]} \
          --headless \
          --readonly \
          --project={config[ilastik_track_proj]} \
          --raw_data={input.raw} \
          --prediction_maps={input.probs} \
          --export_source=\"Plugin\" \
          --export_plugin=\"CSV-Table\" \
          --output_filename_format={params.output_file}"
```