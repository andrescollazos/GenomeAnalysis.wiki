The diagram below shows the main steps of the project, organized into genome assembly (green), transcriptome and expression analysis (blue), and extra analyses (red).

![Workflow of the project](https://github.com/andrescollazos/GenomeAnalysis/blob/main/docs/images/workflow.jpeg)

The steps below are listed in the order they will be carried out during the project.

### 1. Quality control and trimming
Illumina DNA reads will be checked for quality with FastQC before and after trimming. Trimmomatic will be used to remove adapters and low-quality bases. [Click to see the results](Quality-control-and-trimming)

### 2. Genome assembly
Nanopore long reads will be assembled into contigs using Flye.

### 3. Assembly polishing
Illumina DNA reads will be used to polish the assembly and correct sequencing errors using Pilon.

### 4. Assembly evaluation
The quality of the assembly will be assessed using QUAST and BUSCO.

### 5. Assembly masking
RepeatMasker will be used to identify and mask repetitive regions in the assembly.

### 6. RNA mapping
Trimmed RNA-seq reads will be aligned to the genome using STAR.

### 7. Structural annotation
BRAKER2 will be used to predict gene structures using the masked genome and RNA-seq read alignments.

### 8. Functional annotation
Predicted genes will be annotated with eggNOGmapper to assign putative functions.

### 9. Read counting
Trimmed RNA-seq reads will be mapped to the genome using STAR, and gene counts will be generated with featureCounts.

### 10. Differential expression analysis
Gene counts will be analyzed with DESeq2 to identify genes that are differentially expressed between control and heat stress conditions.

### 11. Assembly scaffolding (Extra)
Hi-C reads will be used with Yahs to scaffold the assembly and improve its structure.

### 12. Gene enrichment analysis (Extra)
rrvgo will be used to perform gene enrichment analysis on unique or differentially expressed genes to explore their functional roles.