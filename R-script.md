# Use with Singularity

Usually would use `Rscript --vanilla`, but that doesn't work with `renv` because `--vanilla` combines `--no-init-file` with the other flags.

Running without `--vanilla` clogs the temp dir (?), leading to the following error: `bash Fatal error: cannot create 'R_TempDir'

Thus...

```r
Rscript --no-save --no-restore --no-environ --no-site-file $script
```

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

# Parse arguments

```r
#!/usr/bin/env Rscript

library(argparser)
library(tidyverse)

# Create a parser
p = argparser::arg_parser("Combine ABBA BABA sliding windows data into single file.")

# Add arguments
p = argparser::add_argument(p,
                            arg = "--input",
                            help = "Input files",
                            type = "character",
                            nargs = Inf)

p = argparser::add_argument(p,
                            arg = "--output",
                            help = "Output file",
                            type = "character",
                            nargs = 1)

# Parse args
args = argparser::parse_args(p)

# Get args
print(args$input)
```