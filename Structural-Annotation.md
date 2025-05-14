The softmasked genome, mapped RNA-seq reads, and the `embryophyte_proteomes` database were used to perform structural annotation with `BRAKER2`. The resulting GFF file was then processed with `AGAT` to standardize formatting, assign gene IDs, extract annotation statistics, and retrieve predicted protein sequences for downstream analysis.

[RNA Mapping](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/06_rna_mapping/01_rna_mapping.sh) | [Braker script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/07_structural_annotation/07_braker.sh) | [AGAT script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/07_structural_annotation/02_post_processing.sh) | [Extract gene lengths and exon counts script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/07_structural_annotation/03_extract_statistics.sh) | [Plots script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/07_structural_annotation/04_plots.py) | [Full statistics](https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/07_structural_annotation/braker_standardized.statistics.txt) 

<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>Count</th>
      <th>Total length (bp)</th>
      <th>% of chromosome</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Chromosome 3</td>
      <td>–</td>
      <td>16,981,810</td>
      <td>100%</td>
    </tr>
    <tr>
      <td>Gene space</td>
      <td>2932</td>
      <td>8,006,512</td>
      <td>47.1%</td>
    </tr>
    <tr>
      <td>CDS</td>
      <td>3225</td>
      <td>3,651,888</td>
      <td>21.5%</td>
    </tr>
    <tr>
      <td>Introns</td>
      <td>14,922</td>
      <td>5,449,492</td>
      <td>32.1%</td>
    </tr>
  </tbody>
</table>

**Table 1.** Summary of structural annotation features and genome coverage.


BRAKER2 predicted 2932 protein-coding genes and 3225 transcripts, suggesting that around 10% of genes have multiple isoforms. On average, each transcript contained 5.6 exons and 4.6 introns, and the mean gene length was 2730 bp. The longest gene identified was 46,283 bp.

The total annotated gene space spanned approximately 8.0 Mb, which corresponds to 47% of the assembled chromosome 3. Of the total chromosome length, coding sequences (CDS) accounted for roughly 21.5%, while introns covered about 32%. These results suggest a moderately compact structure, with approximately 80% of genes containing more than one exon and limited isoform diversity.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/07_structural_annotation/genes_length_dist.png?raw=true" />
</p>

**Figure 1.** Distribution of gene lengths in the annotated chromosome. The majority of genes are between 0-3 kb in length, with a few long genes exceeding 20 kb.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/07_structural_annotation/exons_dist.png?raw=true" />
</p>

**Figure 2.** Distribution of exon counts per transcript in the annotated chromosome. Most transcripts contain fewer than 10 exons


<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/07_structural_annotation/chromosome_space.png?raw=true" />
</p>

**Figure 3.** Distribution of genome space usage in chromosome 3. CDS regions account for 21.5% of the genome, introns for 32.1%, and intergenic regions for 46.4%.
