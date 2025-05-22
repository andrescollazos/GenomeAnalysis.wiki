## Time Frame
The table below shows the steps, tools, and estimated runtimes for each analysis.

| Date   | Hours | Process                     | Software         | Estimated Time                     | Status     |
|--------|-------|-----------------------------|------------------|------------------------------------|------------|
| 03/04  | 2     | Project Planning            | —                | 2h                                 | :white_check_mark:         |
| 07/04  | 2     | [Quality Control](Analyses-and-Software#1-quality-control-and-trimming)             | FastQC           | DNA: 15 min         | :white_check_mark: |
| 07/04  | 2     | [Short Reads preprocessing](Analyses-and-Software#1-quality-control-and-trimming)    | Trimmomatic      | DNA: 5 min/sample/ (2 cores) | :white_check_mark:           |
| 07/04  | 2     | [Quality Control on Trimmed](Analyses-and-Software#1-quality-control-and-trimming)   | FastQC           | DNA: 15 min       | :white_check_mark: |
| 10/04  | 4     | [Genome Assembly](Analyses-and-Software#2-genome-assembly)             | Flye             | 5h (16 cores)                      | :white_check_mark: |
| 16/04  | 2     | [Assembly evaluation](Analyses-and-Software#4-assembly-evaluation)         | QUAST and BUSCO  | 30 min                             | :white_check_mark: |
| 20/04  | 4     | [Assembly polishing](Analyses-and-Software#3-assembly-polishing)          | Pilon            | 12 h                               | :white_check_mark: |
| 25/04  | 2     | [Assembly masking](Analyses-and-Software#5-assembly-masking)            | RepeatMasker     | 1 h 40 min                         | :white_check_mark: |
| 28/04  | 4     | [RNA mapping](Analyses-and-Software#6-rna-mapping)                 | hisat2             | 15 min                             | :white_check_mark: |
| 29/04  | 4     | [Structural annotation](Analyses-and-Software#7-structural-annotation)       | BRAKER2          | 3 h 20 min                         | :white_check_mark: |
| 02/05  | 4     | [Functional annotation](Analyses-and-Software#8-functional-annotation)       | eggNOGmapper     | 2 h                                | :white_check_mark: |
| 05/05  | 4     | [Read Counting](Analyses-and-Software#9-read-counting)               | featureCounts    | 12 h                               | :white_check_mark: |
| 07/05  | 6     | [Differential Expression](Analyses-and-Software#10-differential-expression-analysis)     | DESeq2           | 10 min                             | :white_check_mark: |
| 09/05  | 2     | [(Extra) Assembly scaffolding](Analyses-and-Software#11-assembly-scaffolding-extra)| Yahs             | 1 h                                | :white_check_mark: |
| 12/05  | 2     | [(Extra) Gene enrichment](Analyses-and-Software#12-gene-enrichment-analysis-extra)     | rrvgo            | 10 min                             | :white_check_mark: |
| 23/05  | 2     | Submit the Wiki                 | GitHub           | —                                  |            |
| 28/05  | 4     | Project Presentation        | Google Slides    | 4 h                                |            |