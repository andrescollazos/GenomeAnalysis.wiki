The diagram below shows the main steps of the project, organized into genome assembly (green), transcriptome and expression analysis (blue), and extra analyses (red).

![Workflow of the project](https://github.com/andrescollazos/GenomeAnalysis/blob/main/docs/images/workflow.jpeg)

The steps below are listed in the order they will be carried out during the project.

### 1. Quality control and trimming
Illumina DNA reads will be checked for quality with FastQC before and after trimming. Trimmomatic will be used to remove adapters and low-quality bases. [Click to see the results](Quality-control-and-trimming)

### 2. Genome assembly
Nanopore long reads will be assembled into contigs using Flye. [Click to see the results](Raw-genome-assembly)

### 3. Assembly polishing
Usin Pilon, illumina DNA reads will be used to polish the assembly and correct sequencing errors. [Click to tsee the results](Assembly-polishing)

### 4. Assembly evaluation
The quality of the assembly will be assessed using QUAST and BUSCO. [Results for the raw assembly](Raw-genome-assembly#quast-evaluation) | [Results for the polished assembly](Assembly-polishing)

### 5. Assembly masking
RepeatMasker will be used to identify and softmask repetitive regions in the assembly. [Click to see the results](Assembly-masking)

### 6. RNA mapping
Trimmed RNA-seq reads will be aligned to the genome using hisat2.

### 7. Structural annotation
BRAKER2 will be used to predict gene structures using the masked genome and RNA-seq read alignments.

### 8. Functional annotation
Predicted genes will be annotated with eggNOGmapper to assign putative functions.

### 9. Read counting
Gene counts will be generated with featureCounts and the mapped RNA-seq reads.

### 10. Differential expression analysis
Gene counts will be analyzed with DESeq2 to identify genes that are differentially expressed between control and heat stress conditions.

### 11. Assembly scaffolding (Extra)
Hi-C reads will be used with Yahs to scaffold the assembly and improve its structure.

### 12. Gene enrichment analysis (Extra)
rrvgo will be used to perform gene enrichment analysis on unique or differentially expressed genes to explore their functional roles.