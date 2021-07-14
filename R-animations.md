Issue with animated path plots, resolved with assistance from here: https://github.com/ropensci/plotly/issues/957

```r
accumulate_by <- function(dat, var) {
  var <- lazyeval::f_eval(var, dat)
  lvls <- plotly:::getLevels(var)
  dats <- lapply(seq_along(lvls), function(x) {
    cbind(dat[var %in% lvls[seq(1, x)], ], frame = lvls[[x]])
  })
  dplyr::bind_rows(dats)
}

df = test2 %>%
  accumulate_by(~FRAME)

df %>% 
  plot_ly(x = ~COORD_X, y = ~COORD_Y) %>% 
  add_paths(color = ~FISH,
            line = list(simplify = F),
            frame = ~frame) %>% 
  layout(xaxis = list(scaleanchor = "y", scaleratio = 1))
```