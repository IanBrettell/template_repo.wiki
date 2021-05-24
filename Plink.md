# Standard stats

## Fst

```bash
plink1.9 \
    --vcf {input.vcf} \
    --double-id \
    --fst \
    --within {input.pop_file} \
    --out {params.pref}

# Where `input.pop_file` looks like this:
#HG00096 HG00096 GBR
#HG00097 HG00097 GBR
#HG00098 HG00098 GBR
#HG00099 HG00099 GBR
#HG00100 HG00100 GBR
```