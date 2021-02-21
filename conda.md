Activate conda env within bsub job

```bash
for trait in $(echo $traits); do
  bsub \
    -M 10000 \
    -o ../log/20210221_extract_snps_$trait.out \
    -e ../log/20210221_extract_snps_$trait.err \
    """
    conda init bash ;
    source activate fst_env_rhel ;
    gatk SelectVariants \
      -R $ref \
      -V $in_vcf \
      --keep-ids $snps_dir/$trait.list \
      -O $out_dir/$trait.vcf.gz 
    """ ;
done
```