# Start of R script (template):
```r
#!/usr/bin/env Rscript

# Bash script:
# Rscript --vanilla mikk_genome/code/scripts/20200715_r2_decay_mean.R <vcftools.geno.ld file> <output directory> <output prefix (using date today)>

args = commandArgs(trailingOnly = TRUE)

# Import libraries

library(tidyverse)

# Collect variables from bash script

file_in <- args[1]
dir_out <- args[2]
```