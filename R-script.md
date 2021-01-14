# Start of R script (template):
```r
#!/usr/bin/env Rscript

# Bash script:
# Rscript --vanilla <R_script_name> <file_in> <dir_out>

args = commandArgs(trailingOnly = TRUE)

# Import libraries

library(tidyverse)

# Collect variables from bash script

file_in <- args[1]
dir_out <- args[2]
```