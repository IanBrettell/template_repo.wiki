## DataVoyager

```julia
using VegaDatasets

cars = dataset("cars")

cars |> Voyager()
```

## Data wrangling

### General

```julia
cars |>
    # filter rows
    @filter(_.Origin=="USA") |>
    # save
    save("us_cars.csv")
```

```julia
# load file
load("us_cars.csv") |>
    # plot with vegalite
    @vlplot(:point, x = :Miles_per_Gallon, y = :Weight_in_lbs, color = "Cylinders:n")
```
### Load and save
```julia
# Load from `xlsx`
load("data/cars.xlsx", "cars!C1:G41")
# Save
save("cars.csv", cars)
```

### Tables
Implemented with `TableTraits.jl`
* No abstract supertype.
* Covers any tabular data package that can iterate named tuples.