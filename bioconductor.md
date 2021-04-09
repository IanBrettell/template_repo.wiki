# biomaRt

## Pull data

```r
## Select dataset
olat_mart = biomaRt::useEnsembl(biomart = "ensembl", dataset = "olatipes_gene_ensembl")
## Get attributes of interest (exon ID, chr, start, end)
exons <- biomaRt::getBM(attributes = c("chromosome_name", "ensembl_gene_id", "ensembl_transcript_id", "transcript_start", "transcript_end", "transcript_length", "ensembl_exon_id", "rank", "strand", "exon_chrom_start", "exon_chrom_end", "cds_start", "cds_end"),
               mart = olat_mart)
## Convert exons to GRanges
exon_ranges = GenomicRanges::makeGRangesFromDataFrame(exons,
                                                      ignore.strand = T,
                                                      seqnames.field = "chromosome_name",
                                                      start.field = "exon_chrom_start",
                                                      end.field = "exon_chrom_end")
```

# GenomicRanges