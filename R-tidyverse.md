# Refer to data inside tidyverse pipe

Use `.`
```r
risk_list = readr::read_tsv(target_snp_df,
                            col_names = T) %>% 
  split(., f = .$BIN_100)
```