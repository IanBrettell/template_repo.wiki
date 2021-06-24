# Yaml config

## HTML with bells and whistles
```yaml
date: '`r format(Sys.Date())`'
output:
  html_document:
    toc: true
    toc_float: true
    dev: 'svg'
    number_sections: true
    pandoc_args: --lua-filter=color-text.lua
    highlight: pygments  
```

Check out `ymlthis` for a helper tool: https://ymlthis.r-lib.org/

## Notebook
```yaml
output: html_notebook
editor_options: 
  chunk_output_type: inline
```

# Chunk options
## Show two figures side by side
```
{r, fig.show="hold", out.width='50%', fig.cap = "SNPs per Mb vs proportion of chr covered by exons"}
# Then generate two plots inside chunk
```

# Include images

```r
knitr::include_graphics("hv_6_29398579-32246747.png")
```

## Automatically copy plot to folder of current notebook for rendering

```r
```{r, include = F}
# copy to same directory as current notebook
current_dir = dirname(rstudioapi::getSourceEditorContext()$path)

new_path = file.path(current_dir, basename(out_plot))

file.copy(out_plot, new_path, overwrite = T)

```{r}
knitr::include_graphics(basename(out_plot))
```

# Tufte format

Examples:

* https://brettellebi.github.io/statistical_rethinking/

## Latex in figure captions

```r
$\\mu$
```

# LaTeX generally

## Big chunk

```latex
$$
y_i \sim Normal(\mu, \sigma) \\
\mu_i = \alpha + \beta x_i
$$
```