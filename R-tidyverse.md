## Refer to data inside tidyverse pipe

Use `.`
```r
risk_list = readr::read_tsv(target_snp_df,
                            col_names = T) %>% 
  split(., f = .$BIN_100)
```

## Mutate multiple columns in the same way
```r
final_df = final_df %>% 
  dplyr::mutate(dplyr::across(c("p2", "p3"),
                              ~dplyr::recode(.x, !!!rename_vec)))
```