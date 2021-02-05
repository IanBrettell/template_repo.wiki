## DataVoyager

```julia
using VegaDatasets

cars = dataset("cars")

cars |> Voyager()
```

## Data wrangling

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
    # plot
    
```
