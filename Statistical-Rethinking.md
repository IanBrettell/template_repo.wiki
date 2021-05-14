# Geocentric models

## Grid approximation

```r
w = 6; n = 9
p_grid = seq(from = 0, to = 1, length.out = 100)
posterior = dbinom(w, n, p_grid) * dunif(p_grid, 0, 1)
posterior = posterior / sum(posterior)

samples = sample(p_grid, 1e5, prob = posterior, replace = T)
rethinking::dens(samples)
```
 
## Prior predictive simulation

```r
sample_mu = rnorm(1e4, 178, 20)
sample_sigma = runif(1e4, 0, 50)
prior_h = rnorm(1e4, sample_mu, sample_sigma)
rethinking::dens(prior_h)
```

## Intervals

[https://brettellebi.github.io/statistical_rethinking/3-2-sampling-to-summarize.html](https://brettellebi.github.io/statistical_rethinking/3-2-sampling-to-summarize.html)

```r
rethinking::PI(samples, prob = .5)
rethinking::HPDI(samples, prob = 0.5)
```

## Recipe for generating predictions and intervals from the posterior of a fit model:

1. Use `link` to generate distributions of posterior values for <img src="https://render.githubusercontent.com/render/math?math=\mu">. The default behaviour os `link` is to use the original data, so you have to pass it a list of new horizontal axis values you want to plot posterior predictions across.
1. Use summary functions like `mean` or `PI` to find averages and lower and upper bounds of $\mu$ for each value of the predictor variable.
1. Finally, use plotting functions like `lines` and `shade` to draw the lines and intervals. Or you might plot the distributions of the predictions, or do further numerical calculations with them. It's really up to you.

