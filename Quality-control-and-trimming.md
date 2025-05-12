Illumina DNA reads were checked for quality with FastQC before and after trimming. Trimmomatic was used to remove adapters and low-quality bases.

* [Before trimming](#before-trimming)
* [Trimming](#trimming)
* [After trimming](#after-trimming)


## Before trimming

[Click here to see the script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/01_preprocessing/01_before_trimming.sh)

### 1. Per base sequence quality

The per base sequence quality for both R1 (Forward) and R2 (Reverse) reads is overall very good. Most base positions have quality scores well above Q30, which means the reads are highly reliable. As expected, there's a slight drop in quality toward the end of the reads, especially in R2, but the scores still stay above Q20. This drop is common in Illumina sequencing and happens due to signal decay and phasing issues during the later cycles. This result is expected, as the provided reads were already cleaned before this step.

<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/01_per_base_seq_quality_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/01_per_base_seq_quality_r2.png?raw=true" width="45%"/>
</p>

**Figure 1.** Per base sequence quality for R1 and R2

### 2. Per sequence quality scores

The per sequence quality scores for both R1 and R2 show that most reads have an average quality above Q30, meaning that the majority of reads are reliable and can be used without the need for additional filtering.
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/02_per_seq_quality_scores_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/02_per_seq_quality_scores_r2.png?raw=true" width="45%"/>
</p>

**Figure 2.** Per sequence quality scores for R1 and R2

### 3. Per base sequence content ⚠️

The per base sequence content plots for both R1 and R2 reads show an imbalance in base composition during the first ~10 to 12 bases. After that, the proportions of A, T, G, and C level out and remain stable across the rest of the read. Since this bias disappears quickly and the rest of the read stays balanced, with the base lines running mostly parallel, it shouldn't affect downstream analyses.

<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/03_per_base_seq_content_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/03_per_base_seq_content_r2.png?raw=true" width="45%"/>
</p>

**Figure 3.** Per base sequence content for R1 and R2

### 4. Per sequence GC content

The GC content distribution for both R1 and R2 reads shows a clean, single peak around 43%, with the red curve closely matching the theoretical curve. This means that the reads are evenly sampled from the genome without signs of contamination or bias. If there had been contamination or technical issues, we might see a shift in the red curve compared to the theoretical one or multiple peaks. The shape of the distribution is as expected for high-quality genomic DNA.

<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/04_per_seq_GC_content_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/04_per_seq_GC_content_r2.png?raw=true" width="45%"/>
</p>

**Figure 4.** Per sequence GC content

### 5. Per base N content ✅

The per base N content plot shows 0% across all positions for both R1 and R2 reads. This means that there are no ambiguous bases in the dataset, which confirms that the sequencing was successful.
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/05_per_base_n_content_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/05_per_base_n_content_r2.png?raw=true" width="45%"/>
</p>

**Figure 5.** Per base N content for R1 and R2

### 6. Sequence length distribution ⚠️

The sequence length distribution for both R1 and R2 reads shows that most reads are 150 bp long, with a relatively small number of shorter reads between 139 to 149 bp. This variation in read length likely explains the warning given by FASTQC. Overall, the distribution is expected for high-quality Illumina sequencing data.

<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/06_seq_length_dist_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/06_seq_length_dist_r2.png?raw=true" width="45%"/>
</p>

**Figure 6.** Sequence length distribution for R1 and R2

### 7. Sequence duplication levels ⚠️

The sequence duplication levels for both R1 and R2 show that around 67-69% of sequences would remain after deduplication. This means that approximately 31-33% of the reads are duplicated. While some duplication is expected in high-coverage genome sequencing, FASTQC issues a warning when duplication levels are above 20%, and an error when they exceed 50%. Although this dataset is below the error threshold, the duplication level is relatively high.
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/07_duplication_levels_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/07_duplication_levels_r1.png?raw=true" width="45%"/>
</p>

**Figure 7.** Sequence duplication levels for R1 and R2

### 8. Overrepresented sequences

No overrepresented sequences were detected in either R1 or R2, meaning that no single read appears more than 0.1% of the total. This confirms that there is no adapter contamination or unexpected sequence bias in the dataset.

### 9. Adapter content

The adapter content for both R1 and R2 is 0% across all positions, meaning that no adapter sequences were detected in the reads. Since the provided reads were already cleaned, this result is expected
<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/08_adapter_content_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/01_before_trimming/08_adapter_content_r1.png?raw=true" width="45%"/>
</p>

**Figure 8.** Adapter content for R1 and R2

### 10. Kmer content

The k-mer content check shows that there are no overrepresented k-mers in R1 or R2. This means that no short DNA sequences appear too often in the reads, and there’s no unusual pattern along the read positions. This confirms that the data is clean and doesn’t show signs of technical issues.


## Trimming

[Click here to see the script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/01_preprocessing/02_trimming.sh)

A total of 20,979,851 paired reads were processed. Most of the reads (96.13%) passed the filters and were kept as full pairs, which makes sense since the data was already clean. A small fraction had only one read passing: 2.06% had only R1 surviving, and 1.41% had only R2 surviving. These were kept as unpaired. Just 0.40% of the pairs were dropped completely because both reads failed the filters.

## After trimming
[Click here to see the script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/01_preprocessing/03_after.trimming.sh)

As expected, trimming did not change much because the reads were already clean. The per base sequence quality shows a slight improvement, with a few low-quality ends removed, confirming the reads were in good shape to begin with.

<p float="left">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/02_after_trimming/01_per_base_seq_quality_r1.png?raw=true" width="45%"/>
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/02_after_trimming/01_per_base_seq_quality_r2.png?raw=true" width="45%"/>
</p>

Figure 9. Per base sequence quality for R1 and R2

Other quality metrics stayed the same. The length distribution did not change because Trimmomatic had nothing to trim based on the settings. The base composition bias in the first ~10 to 12 bases is still there, which makes sense since trimming does not touch the start of the reads. This bias is probably from the library prep.

Sequence duplication levels remained around 31-33%, same as before trimming. This is expected, since trimming does not remove duplicated reads and the duplication is likely from sequencing depth or biological reasons.

### K-mers

After trimming, in R2, FastQC detected a single overrepresented k-mer (CAAAAAT) appearing most frequently at position 1, with 69,550 occurrences. This likely results from the LEADING:20 setting, which trims low-quality bases from the 5′ end. Trimming may have exposed CAAAAAT as the new starting sequence in many reads, leading to a positional bias that wasn’t present before.

<img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/01_preprocessing/02_after_trimming/k-mers_r2.png?raw=true" width="45%"/>
</p>

Figure 10. K-mer content in R2


