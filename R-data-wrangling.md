## Use dynamic variable with `dplyr::summarise()`

```r
cor_out = out %>% 
  # add R^2
  dplyr::summarise(R2 = cor(PROP_KAGA, .data[[TARGET_PHENO]])) %>% 
  dplyr::pull(R2)
```

## Get string recognised as variable

```r
eval(as.name(STRING))
```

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

## Nested if else

https://stackoverflow.com/questions/52028764/multiple-condition-if-else-using-dplyr-custom-function-or-purr

```r
df %>% 
  dplyr::mutate(RISK_ALLELE = dplyr::case_when(
    risk_allele == COUNTED ~ "counted",
    risk_allele == ALT ~ "alt",
    TRUE ~ NA_character_
    )
# Where the last is a catch-all for any rows that don't match the criteria
```

## Rename columns matching string

```r
test %>%
    dplyr::rename_with(~str_split(.x, pattern = "_", simplify = T) %>% 
                       subset(select = 1),
                       .cols = matches("_"))
# Or, if looking to run on multiple data frames, some of which have `Total Vertabrae` and others have `Total`...
test %>%
    dplyr::rename_with(dplyr::recode, `Total Vertebrae` = "Total") 
```

## Dates

### Incomplete dates
```r
# e.g. c("7/20", "2/19")
lubridate::parse_date_time(DATE, orders = "my")
```

## Round up to nearest interval

```r
round.choose <- function(x, roundTo, dir = 1) {
  if(dir == 1) {  ##ROUND UP
    x + (roundTo - x %% roundTo)
  } else {
    if(dir == 0) {  ##ROUND DOWN
      x - (x %% roundTo)
    }
  }
}
# Examples
#> round.choose(17,5,1)   #round 17 UP to the next 5th
#[1] 20
#> round.choose(17,5,0)   #round 17 DOWN to the next 5th
#[1] 15
#> round.choose(17,2,1)   #round 17 UP to the next even number
#[1] 18
#> round.choose(17,2,0)   #round 17 DOWN to the next even number
#[1] 16
```