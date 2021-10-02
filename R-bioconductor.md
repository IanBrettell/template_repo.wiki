# biomaRt

## Pull data

### Medaka

```r
## Select dataset
olat_mart = biomaRt::useEnsembl(biomart = "ensembl", dataset = "olatipes_gene_ensembl")

## Convert genes to GRanges
gene_ranges = biomaRt::getBM(attributes = c("chromosome_name",
                                            "start_position",
                                            "end_position",
                                            "ensembl_gene_id"),
                             mart = olat_mart) %>%
  GenomicRanges::makeGRangesFromDataFrame(ignore.strand = T,
                                          seqnames.field = "chromosome_name",
                                          start.field = "start_position",
                                          end.field = "end_position")
## Convert exons to GRanges
exon_ranges = biomaRt::getBM(attributes = c("chromosome_name",
                                            "exon_chrom_start",
                                            "exon_chrom_end",
                                            "ensembl_gene_id",
                                            "ensembl_transcript_id",
                                            "ensembl_exon_id"),
                             mart = olat_mart) %>%
  GenomicRanges::makeGRangesFromDataFrame(ignore.strand = T,
                                          seqnames.field = "chromosome_name",
                                          start.field = "exon_chrom_start",
                                          end.field = "exon_chrom_end")
```

### Humans

```r
# List databases
biomaRt::listMarts()

# Choose database (biomart) and list datasets within it
mart = biomaRt::useMart("ENSEMBL_MART_SNP")
listDatasets(mart)

# Choose dataset
mart = biomaRt::useMart(biomart = "ENSEMBL_MART_SNP", dataset = "hsapiens_snp")

# List attributes available in dataset
biomaRt::listAttributes(mart)


```

## Filter for specific values and attributes

```r
olat_mart = biomaRt::useEnsembl(biomart = "ensembl", dataset = "olatipes_gene_ensembl")

# List available attributes 
test = biomaRt::listAttributes(olat_mart)

# Specify target attributes
target_atts = c("ensembl_transcript_id_version",
                "chromosome_name",
                "transcript_start",
                "transcript_end",
                "ensembl_gene_id",
                "entrezgene_id",
                "external_gene_name",
                "external_gene_source",
                "hgnc_symbol",
                "start_position",
                "end_position",
                "strand"
                )

# Get relevant info filtering for transcript names
out = biomaRt::getBM(target_atts,
                     filters = "ensembl_transcript_id_version",
                     values = df$transcripts,
                     mart = olat_mart)
```

# GRanges

Docs here: [https://bioconductor.org/packages/release/bioc/vignettes/GenomicRanges/inst/doc/GenomicRangesIntroduction.html](https://bioconductor.org/packages/release/bioc/vignettes/GenomicRanges/inst/doc/GenomicRangesIntroduction.html)

## Convert quickly to GRanges if DF has three columns (chr, start, end)

```r
med_genome = regioneR::toGRanges(med_chr_lens)
```

## Find non-overlapping regions

```r
```