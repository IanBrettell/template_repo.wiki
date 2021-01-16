# Set up project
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