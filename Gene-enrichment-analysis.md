To identify overrepresented biological processes among the genes differentially expressed under heat stress, GO terms from the `eggNOG-mapper` functional annotation and significant DEGs from `DESeq2`  ($padj < 0.05$ and $|log2FC| > 1$) were used to perform a gene enrichment analysis with `GOStats`. The results were then processed with `rrvgo` to reduce redundancy among GO terms and aid visualization


[Gene enrichment analysis script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/12_gene_enrichment/gene_enrichment.R)

