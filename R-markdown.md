# Yaml config

## HTML with bells and whistles
```yaml
output:
  html_document:
    toc: true
    toc_float: true
    number_sections: true
    keep_md: true
    pandoc_args: ["--lua-filter=color-text.lua"]
    highlight: breezedark  
```
## Notebook
```yaml
output: html_notebook
editor_options: 
  chunk_output_type: inline
```