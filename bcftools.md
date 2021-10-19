## Query VCF and output in desired format

**NOTE**: an extra backslash needs to be added to the newline when using in Snakemake shell (e.g. `\\n` instead of `\n`)

e.g. chr, pos, and MAF
```bash
bcftools query \
  --format '%CHROM\t%POS\t%INFO/MAF\n' \
  --output <output_file> \
  <input_vcf>
```

Info and each sample's genotype
```bash
bcftools query \
    --format '%CHROM,%POS,%INFO/END,%INFO/SVTYPE,%INFO/SVLEN[,%GT]\n' \
    --output {output[0]} \
    {input.vcf} \
        2> {log}
```