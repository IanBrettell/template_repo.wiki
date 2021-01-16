## Set up project
1. Navigate to repo and start julia
```bash
cd <repo>
julia
```
2. Enter package mode and activate environment
```julia
]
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

## Convert notebook to other formats
```bash
# to markdown
jupyter nbconvert --to markdown <path/to/notebook>
# to script
jupyter nbconvert --to script <path/to/notebook>
```