### Load packages

```r
library(googledrive)
library(googlesheets4)
```

### Find folder to get ID

```r
googledrive::drive_find("AFL Bets")
## A tibble: 4 x 3
#  name                                    id                                           drive_resource   
#* <chr>                                   <chr>                                        <list>           
#1 AFL Bets/2021 AFL bets                  1pXL3OXUHnHCNb6WVUpouLHrlIVKMORmtNgOwvwufCKA <named list [34]>
#2 AFL Bets                                1s4PcHNZrjKzJL13yiy4XfnAS5h2-sTim            <named list [33]>
#3 Copy of Copy of AFL Bets - How it works 1ggg2E7IT7hf6wKQwFOtZVCcWO_WJQhSWYJRJGHN4a3I <named list [34]>
#4 Copy of AFL Bets - How it works         1F1Eu8VZ9HPtyQmHyed2MULOIDpvq7XjQNWy9MIoeKRc <named list [34]>
```

### List files in folder

```r
googledrive::drive_ls(as_id("1s4PcHNZrjKzJL13yiy4XfnAS5h2-sTim"))
```

### Create file and move to folder

```r
# Create file
googlesheets4::gs4_create("2021 AFL bets", sheets = list(round_9 = out_final))
# Get file ID
googledrive::drive_find("AFL bets")
# Send to AFL Bets folder
googledrive::drive_mv("2021 AFL bets", path = as_id("1s4PcHNZrjKzJL13yiy4XfnAS5h2-sTim"))
```

### Update cells in sheet

```r
googlesheets4::range_write("1TM_bYj3bbiysHYFze0aJ0mwvLWLdTgML2IHouxXmhVE",
                           out_final,
                           sheet = "round_9",
                           range = "A1:L10")
```