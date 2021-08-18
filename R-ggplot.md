# Custom theme

Example here: https://bookdown.org/content/4857/adventures-in-covariance.html#varying-slopes-by-construction

## Custom colour palettes

### Create vector of colours

```r
electro_angler = c("#7400b8", "#6930c3", "#5e60ce", "#5390d9", "#4ea8de", "#48bfe3", "#56cfe1", "#64dfdf", "#72efdd", "#80ffdb")
```

### Use vector to make palette

```r
new_pal = grDevices::colorRampPalette(electro_angler_pal)
scales::show_col(new_pal(20))
```

### Use in a continous scale

```r
scale_colour_gradientn(colours = new_pal(100))
```

### Get RGB codes from existing palette

```r
pal = hue_pal()(n)
```

### Some test palettes

```r
warm_autumn = c("#03071e", "#370617", "#6a040f", "#9d0208", "#d00000", "#dc2f02", "#e85d04", "#f48c06", "#faa307", "#ffba08")

saturation_rainbow = c("#f77cb5", "#f33a56", "#f6673a", "#f3b61f", "#49a379", "#55b6b0", "#631e68")

riviera = c("#05668d", "#028090", "#00a896", "#02c39a", "#f0f3bd")

pastels = c("#ffadad", "#ffd6a5", "#fdffb6", "#caffbf", "#9bf6ff", "#a0c4ff", "#bdb2ff", "#ffc6ff", "#fffffc")
```

### Make palettes darker or lighter

```r
library(karyoploteR)
darker(pal_paddle, amount = 100)
lighter(pal_paddle, amount = 100)

# To avoid loading karyoploteR...
darker = function (col, amount = 150) 
{
    if (!all(is.color(col))) 
        stop("All elements in col must be valid colors. Use is.col(col) to check it.")
    if (!methods::is(amount, "numeric") || length(amount) != 
        1) 
        stop("amount must be a single number")
    if (amount > 255 || amount < 0) 
        stop("amount must be a number between 0 and 255")
    .darker <- function(col, amount) {
        if (is.na(col)) 
            return(NA)
        new.col <- ((grDevices::col2rgb(col)) - amount)/255
        new.col[new.col[, 1] < 0, 1] <- 0
        return(grDevices::rgb(t(new.col)))
    }
    return(unlist(lapply(col, .darker, amount)))
}

lighter = function (col, amount = 150) 
{
    if (!all(is.color(col))) 
        stop("All elements in col must be valid colors. Use is.col(col) to check it.")
    if (!methods::is(amount, "numeric") || length(amount) != 
        1) 
        stop("amount must be a single number")
    if (amount > 255 || amount < 0) 
        stop("amount must be a number between 0 and 255")
    .lighter <- function(col, amount) {
        if (is.na(col)) 
            return(NA)
        new.col <- ((grDevices::col2rgb(col)) + amount)/255
        new.col[new.col[, 1] > 1, 1] <- 1
        return(grDevices::rgb(t(new.col)))
    }
    return(unlist(lapply(col, .lighter, amount)))
}
```

### Create named vector to use in `scale_fill_manual()` and the like

```r
fill_pal = c("Educational attainment" = "#00afbb",
             "Height" = "#FFBF00",
             "BMI" = "#0bc166",
             "IBD" = "#360568",
             "Pigmentation" = "#fc4e07")
```

## Save plot

```r
ggsave(here("plots", "20210114_global_maf_distributions.svg"),
       device = "svg",
       units = "cm",
       width = 19.5,
       height = 12)
```

## Arrange in grid

See here: <https://www.r-bloggers.com/2017/07/ggplot2-easy-way-to-mix-multiple-graphs-on-the-same-page/>

## Arrange with picture

See here: [https://brettellebi.github.io/mikk_genome/20210301_repeats.html#compile-into-final-figure](https://brettellebi.github.io/mikk_genome/20210301_repeats.html#compile-into-final-figure)

```r
final_svtype = ggdraw() +
  draw_plot(repeat_cov_plot,
            x = 0, y = .7, width = .4, height = .3) +
  draw_plot(hist_plot,
            x = .4, y = .7, width = .6, height = .3) +
  draw_image(circos_repeats_path,
             x = 0, y = 0, width = 1, height = .7) +
  draw_plot_label(label = c("A", "B", "C"), size = 15,
                  x = c(0, .4, 0), y = c(1, 1, .7))

final_svtype
```

## Reverse legend labels with `ggplotly`

When using reversed labels in the plot, e.g. with `coord_flip`, `ggplotly` uses the default order.

Solution from here: [https://stackoverflow.com/questions/59611914/reverse-the-legend-order-when-using-ggplotly](https://stackoverflow.com/questions/59611914/reverse-the-legend-order-when-using-ggplotly)

```r
reverse_legend_labels <- function(plotly_plot) {
  n_labels <- length(plotly_plot$x$data)
  plotly_plot$x$data[1:n_labels] <- plotly_plot$x$data[n_labels:1]
  plotly_plot
}

violin_plot %>%
  plotly::ggplotly(height = 1200, width = 800) %>%
  reverse_legend_labels()
```

## Remove panel grid lines
```r
plot +
    theme(panel.grid = element_blank())
```
## Turbo

```r
source("https://gist.githubusercontent.com/jlmelville/be981e2f36485d8ef9616aef60fd52ab/raw/466a6564a86066a9600860cf8058fab5d23e1da5/turbo_colormap.R")
```