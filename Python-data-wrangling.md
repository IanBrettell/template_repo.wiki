## Load libraries

```python
import pandas as pd
```
## Arrays

### Append to array in loop
```python
out = []
for sample in samples.index:
    out.append(samples.loc[sample, "int_floor"])
```

## Read in file with index

```python
pd.read_csv(file, comment="#", skip_blank_lines=True, index_col=0)
```

