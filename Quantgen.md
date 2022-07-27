## Broad-sense heritability

Author: Fanny Defranoux

```python
def var_broad_sense(df, var, between):
    import pingouin as pg
    aov = pg.anova(df, dv=var, between=between, detailed=True)
    (MSg, MSe), np2 = aov['MS'], aov['np2'][0]
    r = (aov['DF'][1]/aov['DF'][0])+1
    h2 = (abs(MSg - MSe)/r)/(abs(MSg-MSe)/r+MSe)
    return h2, np2
```

Use the phenotype as `var`, then the line ID as `between`. 

`h2` and `np2` are two different ways of calculating the heritability. `np2` is the eta-squared and technically an approximation of the heritability. 