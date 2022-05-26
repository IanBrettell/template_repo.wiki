# Example directories:

* [https://github.com/brettellebi/mikk_genome/tree/master/code/snakemake/introgression](https://github.com/brettellebi/mikk_genome/tree/master/code/snakemake/introgression)
* [https://github.com/brettellebi/human_traits_fst/tree/master/code/snakemake/20210625](https://github.com/brettellebi/human_traits_fst/tree/master/code/snakemake/20210625)
* [https://github.com/brettellebi/mikk_genome/tree/master/code/snakemake/nucleotide_diversity](https://github.com/brettellebi/mikk_genome/tree/master/code/snakemake/nucleotide_diversity)
* [https://github.com/brettellebi/somites](https://github.com/brettellebi/somites)

## Adaptive memory by rule

```python
mem_mb = lambda wildcards, attempt: attempt * 600
```

## Wrappers

Don't use, because when running on many samples, they throw the following error:

```bash
CalledProcessError in line 123 of /hps/software/users/birney/ian/repos/somites/workflow/rules/04_F2_calling_blocks.smk:
Command 'source /hps/software/users/birney/ian/miniconda3/envs/snakemake_6.4.1/bin/activate '/hps/software/users/birney/ian/repos/somites/.snakemake/conda/997d854f9e6599c1977b14c8c5c1fcaf'; set -euo pipefail;  /hps/software/users/birney/ian/miniconda3/envs/snakemake_6.4.1/bin/python3.9 /hps/software/users/birney/ian/repos/somites/.snakemake/scripts/tmpzjap6q0s.wrapper.py' returned non-zero exit status 1.
```

## Log files

```bash
# Picard
picard {tool_and_params} &> {log}
# Samtools
samtools index {input} {output} {log}
# GATK
gatk {tool} {input} {output} > {log} 2>&1 # no append, both stdout and stderror
```
For other output formats, see the code for `log_fmt_shell` here: https://snakemake.readthedocs.io/en/stable/_modules/snakemake/script.html#Snakemake.log_fmt_shell.

### Using `log` and `script` together

R:
```r
log <- file(snakemake@log[[1]], open="wt")
sink(log)
sink(log, type = "message")
[rest of script]
```

Python:

```python
import sys,os
import logging, traceback
logging.basicConfig(filename=snakemake.log[0],
                    level=logging.INFO,
                    format='%(asctime)s %(message)s',
                    datefmt='%Y-%m-%d %H:%M:%S',
                    )
def handle_exception(exc_type, exc_value, exc_traceback):
    if issubclass(exc_type, KeyboardInterrupt):
        sys.__excepthook__(exc_type, exc_value, exc_traceback)
        return

    logger.error(''.join(["Uncaught exception: ",
                         *traceback.format_exception(exc_type, exc_value, exc_traceback)
                         ])
                 )
# Install exception handler
sys.excepthook = handle_exception
```

### In a `run:` block

```python
run:
    with open(log[0], "w") as f:
        sys.stderr = sys.stdout = f
```

Actually this doesn't work:
```python
import sys

with open(snakemake.log[0], "w") as f:
    sys.stderr = sys.stdout = f
    [rest of the script]
```

## Conda env in a singularity container

https://github.com/snakemake/snakemake/issues/590#issuecomment-706737302

## Installing non-conda R packages in conda env

https://stackoverflow.com/questions/64617670/best-way-for-installing-non-conda-dependencies-in-snakemake-conda-environments

# Passing `config` variables

## Into `input` and `output`

```python
input:
        join(config["output_dir"], "raw/{sample}.tif")
output:
        join(config["output_dir"], "h5s/{sample}.h5")
```

## Into `params`

```python
params:
        samples_file = lambda wildcards: config["samples_file"]
```

## Into shell

```python
shell:
    "{config[ilastik]} \
        --headless \
        --project={config[ilastik_project_pixclass]} \
        --readonly \
        --raw_data={input} \
        --export_source=\"Probabilities\" \
        --output_filename_format={output}"
```

## Into shell script script with quotes

```python
run:
    cmd = f"{config['fiji']} --ij2 --headless --console --run {config['convert_to_h5_script']} 'input_tif=\"{input[0]}\",output_h5=\"{output}\"'"
    shell(cmd)
```
## Set params based on file

```python
TRAINING_SAMPLES = pd.read_csv(config["training_samples_file"], comment="#", skip_blank_lines=True, sep=",", index_col=0)

params:
    start = lambda wildcards: TRAINING_SAMPLES.loc[wildcards.training_sample, 'SAMPLE_START'],
    end = lambda wildcards: TRAINING_SAMPLES.loc[wildcards.training_sample, 'SAMPLE_END']
```

# Set params based on input/output

```python
params:
    output_dir = lambda wildcards, output: os.path.dirname(str(output))
```

# Create a string from list of files, adding prefix (e.g. for Picard inputs)

```python
params:
    in_files = lambda wildcards, input: " I=".join(input)
shell:
    """
    picard MergeSamFiles \
        INPUT={params.in_files} \
        OUTPUT={output}
    """
```


# Clean snakemake directory on successful run

DON'T DO THIS! Just add .snakemake to .gitignore to avoid it clogging up the git log.

```python
import shutil

onsuccess:
    shutil.rmtree(".snakemake")
```

# Conditional shell 

```python
rule add_hdrr_coords:
    input:
        os.path.join(config["target_dir"], "segmented/{chr}_{subchr}/{segment}_{strand}.data.txt")
    output:
        os.path.join(config["target_dir"], "cleaned/{chr}_{subchr}/{segment}_{strand}.txt")
    params:
        command = lambda wildcards: "Rscript --no-save --no-restore --no-environ --no-site-file " + config['add_coord_script_forward'] + " $input $output" if wildcards.strand == "1" else "tmp_file=../tmp/" + wildcards.segment + "_" + wildcards.strand + ".data.txt ; tac $input > $tmp_file ; Rscript --no-save --no-restore --no-environ --no-site-file " + config['add_coord_script_reverse'] + " $tmp_file $input $output"
    singularity:
        config["sing_cont_r"]
    shell:
        "input={input}; output={output}; {params.command}"
```

# Rscript

**NOTE**: Path to the script must be relative to the `Snakefile`
**NOTE**: Can't use snakemake's `script` function in the rule when working with `renv`.

And add this to `config.yaml`

```yaml
rscript_command:
    "Rscript --no-save --no-restore --no-environ --no-site-file"
```

Rule:

```python
rule combine_sliding_windows_data_mikk:
    input:
        expand(os.path.join("../introgression/abba_baba/abba_sliding_mikk/{{mikk_line}}", "wsize_" + config["sliding_window_length_131"] + "_msites_" + config["minimum_sites_131"], "{p1}_{p2}_{chr}.txt"),
                p1 = P1S,
                p2 = P2S_AND_KAGA,
                chr = list(set(CHRS)))
    output:
        os.path.join("data/introgression/abba_sliding_final_mikk", config["sliding_window_length_131"] + "_" + config["minimum_sites_131"], "{mikk_line}.txt")
    singularity:
        config["r-base"]
    shell:
        """
        {config[rscript_command]} {config[combine_sliding_window_data_script]} --input {input} --output {output}
        """
```

Script:

```r
#!/usr/bin/env Rscript

# Load libraries

library(tidyverse)

# Read in file, select target columns and write to table

readr::read_csv(snakemake@input[[1]]) %>%
  dplyr::select(FRAME = frame,
                TRACKID = trackId,
                COORD_X = Object_Center_0,
                COORD_Y = Object_Center_1) %>%
  readr::write_csv(snakemake@output[[1]])
```

# Snakefile for tracking (from mikk_behaviour)

```python
# import functions and packages
from os.path import join
import pandas as pd

# load config file and provide content as config object
configfile: "mikk_behaviour/CODE/config/config.yaml"

# load all samples we want to process
samples = pd.read_csv (config["sample_file"], comment="#", skip_blank_lines=True, sep="\t", index_col=0)

# Globals
ASSAYS = ["open_field", "novel_object"]
QUADRANTS = ["q1", "q2", "q3", "q4"]

# Rules
rule all:
    input:
        expand("decompressed/{sample}.avi",
            sample = samples.index),
        expand("trimmed/{assay}/{sample}.avi",
            sample = samples.index,
            assay = ASSAYS),
        expand("split/{assay}/{sample}_{quadrant}.avi",
            sample = samples.index,
            assay = ASSAYS,
            quadrant = QUADRANTS),
        expand("h5_ilastik_colour/{assay}/{sample}_{quadrant}.h5",
            sample = samples.index,
            assay = ASSAYS,
            quadrant = QUADRANTS),
        expand(join(config["ilastik_probs_out_dir"], "{assay}/{sample}_{quadrant}_Probabilities.h5"),
            sample = samples.index,
            assay = ASSAYS,
            quadrant = QUADRANTS),
        expand(join(config["ilastik_tracks_out_dir"], "{assay}/{sample}_{quadrant}_CSV-Table.csv.csv"),
            sample = samples.index,
            assay = ASSAYS,
            quadrant = QUADRANTS),
        expand(join(config["ilastik_objclass_out_dir"], "{assay}/{sample}_{quadrant}-{sample}_{quadrant}_table.csv"),
            sample = samples.index,
            assay = ASSAYS,
            quadrant = QUADRANTS)#,
#        expand(join(config["ilastik_objclass_out_dir"], "{assay}/{sample}_{quadrant}.csv"),
#            sample = samples.index,
#            assay = ASSAYS,
#            quadrant = QUADRANTS)

rule decompress:
    input:
        join(config["input_dir"], "{sample}.avi")
    output:
        "decompressed/{sample}.avi"
    shell:
        "{config[ffmpeg]} -i {input} -pix_fmt nv12 -f avi -vcodec rawvideo {output}"

rule trim:
    input:
        "decompressed/{sample}.avi"
    output:
        "trimmed/{assay}/{sample}.avi"
    run:
        if wildcards.assay == "open_field":
            start = samples.loc[wildcards.sample, "start_of"]
            end = samples.loc[wildcards.sample, "end_of"]
        else:
            start = samples.loc[wildcards.sample, "start_no"]
            end = samples.loc[wildcards.sample, "end_no"]
        frame_rate = samples.loc[wildcards.sample, "frame_rate"]
        cmd = f"{config['fiji']} --ij2 --headless --console --run scripts/trim.ijm 'input_avi=\"{input[0]}\",start=\"{start}\",end=\"{end}\",frame_rate=\"{frame_rate}\",output_avi=\"{output}\"'"
        shell(cmd)

rule split:
    input:
        "trimmed/{assay}/{sample}.avi"
    output:
        "split/{assay}/{sample}_{quadrant}.avi"
    run:
        if wildcards.quadrant == "q1":
            quadrant_dims = samples.loc[wildcards.sample, "q1_dims"]
        elif wildcards.quadrant == "q2":
            quadrant_dims = samples.loc[wildcards.sample, "q2_dims"]
        elif wildcards.quadrant == "q3":
            quadrant_dims = samples.loc[wildcards.sample, "q3_dims"]
        elif wildcards.quadrant == "q4":
            quadrant_dims = samples.loc[wildcards.sample, "q4_dims"]
        frame_rate = samples.loc[wildcards.sample, "frame_rate"]
        cmd = f"{config['fiji']} --ij2 --headless --console --run scripts/split.ijm 'input_avi=\"{input[0]}\",output_avi=\"{output}\",frame_rate=\"{frame_rate}\",quadrant_dims=\"{quadrant_dims}\"'"
        shell(cmd)

rule convert_to_h5_colour:
    input:
        "split/{assay}/{sample}_{quadrant}.avi"
    output:
        "h5_ilastik_colour/{assay}/{sample}_{quadrant}.h5"
    shell:
        "python mikk_behaviour/CODE/scripts/avi2h5.py {input} {output}"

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

rule ilastik_objclass:
    input:
        raw = "h5_ilastik_colour/{assay}/{sample}_{quadrant}.h5",
        probs = join(config["ilastik_probs_out_dir"], "{assay}/{sample}_{quadrant}_Probabilities.h5")
    params:
        output_file = join(config["ilastik_objclass_out_dir"], "{assay}/{sample}_{quadrant}.csv")
    output:
        join(config["ilastik_objclass_out_dir"], "{assay}/{sample}_{quadrant}-{sample}_{quadrant}_table.csv")
    shell:
        "{config[ilastik]} \
          --headless \
          --readonly \
          --project={config[ilastik_objclass_proj]} \
          --raw_data={input.raw} \
          --prediction_maps={input.probs} \
          --export_source=\"Object Predictions\" \
          --table_filename={params.output_file}"

rule objclass_rename:
    input:
        join(config["ilastik_objclass_out_dir"], "{assay}/{sample}_{quadrant}-{sample}_{quadrant}_table.csv")
    output:
        join(config["ilastik_objclass_out_dir"], "{assay}/{sample}_{quadrant}.csv")
    shell:
        "mv {input} {output}"

```

