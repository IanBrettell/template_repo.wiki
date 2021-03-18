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

new_path = file.path(current_dir, basename(file_out))

if (file.exists(new_path) != T){
  file.copy(file_out, new_path)
}

```{r}
knitr::include_graphics(basename(file_out))
```