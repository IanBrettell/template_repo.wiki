# On local

Add julia to path:

```bash
sudo ln -s /Applications/Julia-1.8.app/Contents/Resources/julia/bin/julia /usr/local/bin/julia
```

# On Codon

```bash
ssh proxy-codon
bsub -M 20000 -n 4 -Is bash
module load singularity-3.7.0-gcc-9.3.0-dp5ffrp
singularity shell docker://julia:1.7.0
# Start Julia
julia --threads 4
```

Then within Julia:

```julia
# Replace Depot path
empty!(DEPOT_PATH)
push!(DEPOT_PATH, "/hps/nobackup/birney/users/ian/software/julia_depot")
# Run Pluto
using Pluto
Pluto.run(;host="0.0.0.0", port=1234)
```

Then in a new terminal:

```bash
ssh -L 1234:hl-codon-49-01:1234 proxy-codon
```

Then navigate to the address provided in the first terminal!

# Setup

## NVIDIA container

Repo here: [https://ngc.nvidia.com/catalog/containers/hpc:julia/tags](https://ngc.nvidia.com/catalog/containers/hpc:julia/tags)

```bash
# Build on EBI cluster from image
singularity build --remote sing_conts/julia_2.4.sif docker://nvcr.io/hpc/julia:2.4.0
# ... or from definition file
singularity build --remote sing_conts/julia_2.4.1.sif mikk_paper/mikk_genome/envs/julia_gpu.def
# Run in shell
bsub \
    -P gpu \
    -gpu - \
    -Is \
    """
    singularity shell \
        --nv \
        sing_conts/julia_2.4.sif
    """
```

### Definition file

```singularity
Bootstrap: docker
From: hpc/julia:v2.4.1
Registry: nvcr.io

# Set depot path for wherever you want to house your packages
%environment
    export JULIA_DEPOT_PATH=/nfs/research1/birney/users/brettell/julia
```

### Docker on local

Set library for all packages. 

1. Pull julia image with docker

```bash
docker pull julia:1.6.2 
```

2. Run container, binding local volume

e.g. `/Users/brettell` to `/home`

3. Set package library location and start julia

Guidance here: https://stackoverflow.com/questions/36398629/change-package-directory-in-julia/36400065#36400065

```bash
JULIA_DEPOT_PATH=/home/software/julia_lib julia
```

4. Check that the library location has been properly set:

```julia
DEPOT_PATH
```

5. Run Pluto

```julia
]  add Pluto
using Pluto
Pluto.run(;host="0.0.0.0", port=1234)
```

Change depot path within julia:

```julia
empty!(DEPOT_PATH)
push!(DEPOT_PATH, "/hps/software/users/birney/ian/software/julia_depot")
```

#### Codon

```singularity
Bootstrap: docker
From: julia:1.6.1

# Set depot path for wherever you want to house your packages
%environment
    export JULIA_DEPOT_PATH=/hps/software/users/birney/ian/software/julia_1.6
```

Then build:

```bash
singularity build --remote containers/julia_1.6.1.sif {DEFINITION_FILE}
```

## Docker container

```bash
# Start container
docker run -dit -p 8090:8090 -v /Users/brettell:/mount julia:1.6.2
# Set library path
JULIA_DEPOT_PATH=/mount/software/julia_lib julia
# Start Pluto
using Pluto
Pluto.run(;host="0.0.0.0", port=8090)
```

## Set up project
1. Navigate to repo and start julia
```bash
cd <repo>
julia --threads 4
```
2. Enter package mode by pressing `]`, and activate environment
```julia
activate .
```
3. Add packages
```julia
add DataFrames CSV IJulia <other_packages>
```

## Start Jupyter notebook

```julia
# enter pkg mode
]

# activate and instantiate environment
activate .
instantiate

# exit pkg mode
<backspace>

# start notebook
using IJulia
notebook(dir="<path/to/repo>")
```

Might need to set the jupyter environment variable in julia:
(Guidance here: <https://stackoverflow.com/questions/33024383/r-and-julia-kernels-not-available-in-jupyter-notebook>)

Get jupyter path in terminal
```bash
where jupyter
```
Add in julia
```julia
ENV["JUPYTER"]="<path_to_jupyter>"
Pkg.add("IJulia")
Pkg.build("IJulia")
```

## Port from remote to local

1. Start interactive job

```bash
bsub -m hx-noah-13-06 -Is bash
# Start julia
julia
```

1. Start jupyter notebook as normal

```julia
using IJulia
notebook(<project_dir>)
```

1. Tunnel from local

```bash
ssh -v -NL 8888:localhost:8888 ebi_jnb_in
```

*Note*: make sure port matches the one given with this:

```bash
jupyter notebook list
```

## Convert notebook to other formats
```bash
# to markdown
jupyter nbconvert --to markdown <path/to/notebook>
# to script
jupyter nbconvert --to script <path/to/notebook>
```

# Filesystem
[https://docs.julialang.org/en/v1/base/file/](https://docs.julialang.org/en/v1/base/file/)
```julia
#Get the current working directory.
pwd()
# Temporarily change the current working directory to dir, apply function f and finally return to the original directory.
cd(f::Function, dir::AbstractString=homedir())
# Return the names in the directory dir or the current working directory if not given. 
readdir(dir::AbstractString=pwd();
    join::Bool = false,
    sort::Bool = true,
) -> Vector{String}
#Return an iterator that walks the directory tree of a directory. 
walkdir(dir; topdown=true, follow_symlinks=false, onerror=throw)
#Make a new directory with name `path` and permissions `mode`.
mkdir(path::AbstractString; mode::Unsigned = 0o777)
```

# Pluto

## Start Pluto
```julia
# Navigate to working directory
cd("<working_directory>")
using Pluto
Pluto.run()
```

## Remote tunnel

1. Start a Pluto session on the remote
1. Run:
```bash
ssh -v -NL 1234:localhost:1234 brettell@ebi 
```
3. Click on the link in the remote session!

## Add slider with default and showing value
```julia
@bind arr_length Slider(2:1000; default = 50, show_value = true)
```

# Data wrangling

See notebooks in <https://github.com/brettellebi/statistical_rethinking>

## Arrays

### Create sequence of specific length
```julia
p_grid = range(0, stop = 1, length = arr_length) |> collect
```
### Run if-else statement over array
```julia
map(x -> x < 0.5 ? 0 : 1, p_grid)

# Alternative, less elegant
s = [if i < 0.5 0 else 1 end for i in p_grid]
```
### Append to array
```julia
test = []
for (i, x) in enumerate(traits)
   push!(test, x)
end
```
## Strings
### Concatenate strings with separator
```julia
test_str = join(["Height", traits[1]], "_")
```

# Data frames

## Read in CSV
```julia
df = DataFrame(CSV.File(data_path))
```

## Read in list of CSVs and bind into single DF
```julia
dfs = []
for file in in_files
    sample = replace(basename(file), ".csv" => "")
    df = DataFrame(CSV.File(file, header = ["CHROM", "POS", "ALT", "SVLEN", "SVTYPE", "CHR2", "END","GT","LN","ST"]))
    df[:SAMPLE] = sample
    push!(dfs, df)
end

full_df = reduce(vcat, dfs)
```

### Change number of rows and columns displayed
```julia
ENV["LINES"] = 30
ENV["COLUMNS"] = 200
```

### Get size (dimensions) of DF
```julia
size(df)
```

### Print first or last
```julia
first(df, 6)
last(df, 6)
```

### Get column names
```julia
names(df)
```

### Add column
```julia
df[:SAMPLE] = sample
```

### Extract column

#### As data frame
```julia
df[!, [:labelimageId]]
```

#### As array
```julia
df[!, "labelimageId"]
```

### Get row numbers

```julia
rownumber.(eachrow(df))
```

### Reorder columns
```julia
df[!, indexin(names(df), order)]
```
### Filter rows by matching value
```julia
filter(row -> row.phenotype in ["Educational attainment"], df)
```
### Create data frame via dictionary in loop
```julia
begin
traits = unique(df[!, "phenotype"])
	output = Dict(trait => [] for trait in traits)

	for (i, trait_a) in enumerate(traits)
		# filter for `trait_a`
		df_a = filter(row -> row.phenotype in [trait_a], df)
		for (j, trait_b) in enumerate(traits)
			# Filter for `trait_b`
			df_b = filter(row -> row.phenotype in [trait_b], df)
			# Run KS Test
			p_out = pvalue(ApproximateTwoSampleKSTest(df_a[!, "Fst"], df_b[!, "Fst"]))
			# Append to array
			push!(output[trait_a], p_out)
		end	
	end	
end

new_df = DataFrame(output)
```
Or another way (from here: <https://stackoverflow.com/questions/33989884/convert-dict-to-dataframe-in-julia>):
```julia
# make dictionary names symbols
x = Dict{Symbol,Array{Integer,1}}(:A => [1,2,3], :B => [4,5,6])
df = DataFrame(;x...)
```

# Plotting

## Change size of output in Jupyter
```julia
Gadfly.set_default_plot_size(10cm, 8cm)
```

## Interactive

### `Interact`
```julia
using WebIO
# In Jupyter notebooks
WebIO.install_jupyter_labextension()
# In Jupyter lab
WebIO.install_jupyter_labextension(condajl=true)

using Interact
ui = button()
display(ui)

@manipulate for N in 0:1000
    <code>
end
```

## Distributions
```julia
Plots.plot(Normal(0, 1))
```

## Functions

Handy guide here: [http://mth229.github.io/graphing.html](http://mth229.github.io/graphing.html)
```julia
# plot(function_object, from, to) or plot(f, a, b)
plot(sin, 0, 2pi)
```
# `RCall`

```julia
using RCall
@rlibrary ggplot2
```