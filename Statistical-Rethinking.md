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

## Intervals

[https://brettellebi.github.io/statistical_rethinking/3-2-sampling-to-summarize.html](https://brettellebi.github.io/statistical_rethinking/3-2-sampling-to-summarize.html)

```r
# PI gives you the central area, with .25 left over in each tail
rethinking::PI(samples, prob = .5)
# HDPI keeps the highest point
rethinking::HPDI(samples, prob = 0.5)
```

## Standardisation

Standardising helps us both get a reliable approximation of the posterior as well as build reasonable priors.

```r
d$K <- standardize( d$kcal.per.g )
d$N <- standardize( d$neocortex.perc )
d$M <- standardize( log(d$mass) )
```

## Transformation

In the milk dataset we use the log(female body mass) as a predictor. Why log instead of raw mass? Because taking the log of a measure translates the measure into **magnitudes**. 
 
## Prior predictive simulation

### Basic example

```r
sample_mu = rnorm(1e4, 178, 20)
sample_sigma = runif(1e4, 0, 50)
prior_h = rnorm(1e4, sample_mu, sample_sigma)
rethinking::dens(prior_h)
```

### Extract samples from the prior

```r
prior = rethinking::extract.prior( m5.1 )
mu = rethinking::link( m5.1 , 
            post=prior , 
            data=list( A=c(-2,2) ) )
```

## Fit the model

```r
# Load data
d2 = data(Howell1) %>%
    filter(age >= 18)
# Define average weight
xbar = mean(d2$weight)
# Fit model
m4.3 = rethinking::quap(
    alist(
        height ~ dnorm(mu, sigma),
        mu = a + b*(weight - xbar),
        a ~ dnorm(178, 20),
        b ~ dlnorm(0, 1),
        sigma ~ dunif(0, 50)
    ),
    data = d2)
```

## Plot the data

4.4.3 [https://brettellebi.github.io/statistical_rethinking/4-4-linear-prediction.html#linear-prediction](https://brettellebi.github.io/statistical_rethinking/4-4-linear-prediction.html#linear-prediction)

```r
plot( height ~ weight , data=d2 , col=rangi2 )
post <- extract.samples( m4.3 )
a_map <- mean(post$a)
b_map <- mean(post$b)
curve( a_map + b_map*(x - xbar) , add=TRUE )
```

## Sample from the posterior

```r
post = rethinking::extract.samples(m4.3)
# Each row contains `a`, `b` and `sigma` for the sample. The more frequent parameters are more likely.
```

## Prediction

### Predict mu for a given x_i

```r
mu_at_50 = post$a + post$b * (50 - xbar)
# Plot density
rethinking::dens(mu_at_50, col = rangi2, lwd = 2, xlab = "mu|weight = 50")
# And compatibility interval
rethinking::PI(mu_at_50, prob = .89)
```

### Predict every mu

```r
# Define sequence of weights to compute predictions for
weigth.seq = seq(from = 25, to = 70, by = 1)
# Use link to compute mu for each sample from posterior and each weight in weight.seq
mu = rethinking::link(m4.3, data = data.frame(weight = weight.seq))
# Plot density
rethinking::dens(mu)
```

## Recipe for generating predictions and intervals from the posterior of a fit model:

1. Use `link` to generate distributions of posterior values for <img src="https://render.githubusercontent.com/render/math?math=\large\mu">. The default behaviour of `link` is to use the original data, so you have to pass it a list of new horizontal axis values you want to plot posterior predictions across.
1. Use summary functions like `mean` or `PI` to find averages and lower and upper bounds of <img src="https://render.githubusercontent.com/render/math?math=\large\mu"> for each value of the predictor variable.
1. Finally, use plotting functions like `lines` and `shade` to draw the lines and intervals. Or you might plot the distributions of the predictions, or do further numerical calculations with them. It's really up to you.

