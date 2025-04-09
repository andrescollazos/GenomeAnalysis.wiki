Illumina DNA reads will be checked for quality with FastQC before and after trimming. Trimmomatic will be used to remove adapters and low-quality bases.

## Before Trimming

We ran the command for both illumina clean reads

[`fastqc $FORWARD $REVERSE --outdir=$OUTPUT_DIR -t 2`](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/01_preprocessing/01_before_trimming.sh)

Which outputted two files for each read. We analysed the html files for both.

Sources for interpretation:
[Fastq Utilities Service | BV-BRC](https://www.bv-brc.org/docs/tutorial/fastq_utilities/fastq_utilities.html) and [How to read FastQC results](https://bioinfo.cd-genomics.com/quality-control-how-do-you-read-your-fastqc-results.html)

### 1. Per base sequence quality ✅

The per base sequence quality for both R1 and R2 reads is overall very good. Most base positions have quality scores well above Q30, which means the reads are highly reliable. As expected, there's a slight drop in quality toward the end of the reads, especially in R2, but the scores still stay above Q20. This drop is common in Illumina sequencing and happens due to signal decay and phasing issues during the later cycles. This result is expected, as the provided reads were already cleaned before this step.

<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/01_per_base_seq_quality_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/01_per_base_seq_quality_r2.png?raw=true" width="45%"/>
</p>

**Figure 1.** Per base sequence quality for R1 and R2

### 2. Per sequence quality scores ✅

The per sequence quality scores for both R1 and R2 show that most reads have an average quality above Q30, meaning that the majority of reads are reliable and can be used without the need for additional filtering.
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/02_per_seq_quality_scores_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/02_per_seq_quality_scores_r2.png?raw=true" width="45%"/>
</p>

**Figure 2.** Per sequence quality scores for R1 and R2

### 3. Per base sequence content ⚠️

The per base sequence content graph for both R1 and R2 reads shows that the base proportions are imbalanced during the first ~10-12 positions, but they become stable afterward. This early imbalance is common in Illumina whole-genome sequencing and is likely caused by the end-repair and adapter ligation steps in the TruSeq DNA PCR-free protocol. These steps can favor DNA fragments with certain terminal bases, making some sequences appear more often at the start of the reads. Since this bias disappears quickly and the rest of the read is balanced, it shouldn't affect downstream analysis.
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/03_per_base_seq_content_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/03_per_base_seq_content_r2.png?raw=true" width="45%"/>
</p>

**Figure 3.** Per base sequence content for R1 and R2

### 4. Per sequence GC content ✅

The GC content distribution for both R1 and R2 reads shows a clean, single peak around 43%, with the red curve closely matching the theoretical curve. This means that the reads are evenly sampled from the genome without signs of contamination or bias. If there had been contamination or technical issues, we might see a shift in the red curve compared to the theoretical one or multiple peaks. The shape of the distribution is as expected for high-quality genomic DNA.
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/04_per_seq_GC_content_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/04_per_seq_GC_content_r2.png?raw=true" width="45%"/>
</p>

**Figure 4.** Per sequence GC content

### 5. Per base N content ✅

The per base N content plot shows 0% across all positions for both R1 and R2 reads. This means that there are no ambiguous bases in the dataset, which confirms that the sequencing was successful.
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/05_per_base_n_content_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/05_per_base_n_content_r2.png?raw=true" width="45%"/>
</p>

**Figure 5.** Per base N content for R1 and R2

### 6. Sequence Length Distribution ⚠️

The sequence length distribution for both R1 and R2 reads shows that most reads are 150 bp long, with a relatively small number of shorter reads between 139–149 bp. This variation in read length likely explains the warning given by FASTQC. Overall, the distribution is expected for high-quality Illumina sequencing data.
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/06_seq_length_dist_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/06_seq_length_dist_r2.png?raw=true" width="45%"/>
</p>

**Figure 6.** Sequence Length Distribution for R1 and R2

### 7. Sequence Duplication Levels ⚠️

The sequence duplication levels for both R1 and R2 show that around 67-69% of sequences would remain after deduplication. This means that approximately 31-33% of the reads are duplicated. While some duplication is expected in high-coverage genome sequencing, FASTQC issues a warning when duplication levels are above 20%, and an error when they exceed 50%. Although this dataset is below the error threshold, the duplication level is relatively high.
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/07_duplication_levels_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/07_duplication_levels_r1.png?raw=true" width="45%"/>
</p>

**Figure 7.** Sequence Duplication levels for R1 and R2

### 8. Overrepresented Sequences ✅

No overrepresented sequences were detected in either R1 or R2, meaning that no single read appears more than 0.1% of the total. This confirms that there is no adapter contamination or unexpected sequence bias in the dataset.

### 9. Adapter Content ✅

The adapter content for both R1 and R2 is 0% across all positions, meaning that no adapter sequences were detected in the reads. Since the provided reads were already cleaned, this result is expected
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/08_adapter_content_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/01_preprocessing_docs/docs/images/01_preprocessing/08_adapter_content_r1.png?raw=true" width="45%"/>
</p>

**Figure 8.** Adapter content for R1 and R2

### 10. Kmer Content ✅

The k-mer content check shows that there are no overrepresented k-mers in R1 or R2. This means that no short DNA sequences appear too often in the reads, and there’s no unusual pattern along the read positions. This confirms that the data is clean and doesn’t show signs of technical issues.
