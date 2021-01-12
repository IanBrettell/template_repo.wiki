## Query VCF and output in desired format

e.g. chr, pos, and MAF
```bash
bcftools query \
  --format '%CHROM\t%POS\t%INFO/MAF\n' \
  --output <output_file> \
  <input_vcf>
```