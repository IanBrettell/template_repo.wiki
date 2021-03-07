## Create environment
(At beginning of project)
```
renv::init()
```

## Install packages in environment on new system
```
renv::restore()
```

## Install packages on EBI cluster

```r
install.packages("magick", repo = "https://cloud.r-project.org")
```