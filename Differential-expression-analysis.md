The feature counts were generated using the RNA-seq alignments and the GFF annotation from `eggNOG-mapper`. These counts were used to identify differentially expressed genes with `DESeq2`.

[RNA Mapping script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/06_rna_mapping/01_rna_mapping.sh) | [Feature counts script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/09_read_counting/read_counting.sh) | [Deseq2 script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/10_diff_expression/diff_expression.R)

The analysis included 12 RNA-seq samples: paired-end reads from control and heat-treated conditions, with 3 replicates per condition. On average, about [1.75 million](https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/10_diff_expression/counts.txt.summary) reads per sample were assigned to annotated features. Most unassigned reads were due to unmapped reads, followed by multimapping and missing annotations. Only successfully mapped reads were used for differential expression analysis.

Principal component analysis (PCA) of the expression data showed clear separation along PC1, which captures most of the variance (69%), suggesting a strong transcriptional response to heat stress. The tight clustering of treatment replicates reflects a consistent expression profile under heat, while the spread among controls along PC2 (19%) may reflect natural variability in normal (unstressed) conditions. This pattern suggests a coordinated regulatory shift in response to heat (Figure 1).

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/10_diff_expression/pca.png?raw=true" />
</p>

**Figure 1.** PCA of gene expression across heat stress and control conditions

The MA plot below depicts the relationship between average gene expression (normalized counts) and shrunken log2 fold change across all samples. The log2 fold change reflects the magnitude and direction of gene regulation in response to heat stress. A total of 820 genes were significantly differentially expressed (FDR < 0.1), with 287 genes upregulated (log2FC > 1), including 115 that were highly upregulated (log2FC > 2). Similarly, 335 genes were downregulated (log2FC < –1), with 107 highly downregulated (log2FC < –2). An additional 198 genes showed small but significant changes (–1 < log2FC < 1). The remaining 1383 genes were not significantly affected by the treatment (Figure 2).

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/10_diff_expression/ma.png?raw=true" />
</p>

**Figure 2.** MA plot of gene expression changes under heat stress

The volcano plot highlights genes with large expression changes and strong statistical support. Genes with FDR < 0.1 and |log2FC| > 1 were considered significantly differentially expressed. Upregulated genes appear on the right and downregulated genes on the left, with statistical significance increasing along the y-axis (-log10 adjusted p-value). The distribution is quite symmetric, suggesting a balanced transcriptional response to heat stress in both directions. The top 10 upregulated and top 10 downregulated genes are labeled in the plot for reference.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/10_diff_expression/volcano.png?raw=true" />
</p>

**Figure 3**. Volcano plot highlighting significantly up- and downregulated genes under heat stress.

The following tables summarize the top 10 upregulated and top 10 downregulated genes based on adjusted p-value (q-value). The genes are also sorted by adjusted p-value. For each gene, base mean expression, log₂ fold change, and functional annotation from eggNOG-mapper are shown. Gene names were unavailable for most entries due to the lack of direct orthologs in the database.

<table>
  <thead>
    <tr>
      <th>Gene ID</th>
      <th>Gene Name</th>
      <th>baseMean</th>
      <th>log2FoldChange</th>
      <th>Adjusted p-value</th>
      <th>Description</th>
      <th>COG category</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>NJAPG00000000695</td><td>-</td><td>287.51</td><td>4.93</td><td>5.99e-19</td><td>cell division cycle protein 48</td><td>O</td></tr>
    <tr><td>NJAPG00000024362</td><td>-</td><td>258.90</td><td>4.68</td><td>9.52e-19</td><td>-</td><td>-</td></tr>
    <tr><td>NJAPG00000004753</td><td>-</td><td>324.18</td><td>3.56</td><td>3.07e-18</td><td></td><td></td></tr>
    <tr><td>NJAPG00000034132</td><td>-</td><td>496.34</td><td>3.89</td><td>4.27e-18</td><td>YGGT family</td><td>S</td></tr>
    <tr><td>NJAPG00000000701</td><td>-</td><td>104.08</td><td>5.76</td><td>2.91e-16</td><td>Cell division cycle protein 48 homolog</td><td>O</td></tr>
    <tr><td>NJAPG00000004022</td><td>-</td><td>138.58</td><td>4.34</td><td>1.63e-16</td><td>-</td><td>-</td></tr>
    <tr><td>NJAPG00000002127</td><td>-</td><td>351.11</td><td>4.97</td><td>3.91e-16</td><td>-</td><td>-</td></tr>
    <tr><td>NJAPG00000034114</td><td>-</td><td>1005.97</td><td>3.39</td><td>1.88e-15</td><td>YGGT family</td><td>S</td></tr>
    <tr><td>NJAPG00000003810</td><td>-</td><td>72.78</td><td>5.52</td><td>1.36e-14</td><td>Lipase class 3 family protein</td><td>IOT</td></tr>
    <tr><td>NJAPG00000044107</td><td>-</td><td>21640.68</td><td>4.27</td><td>5.04e-14</td><td>Belongs to the heat shock protein 70 family</td><td>O</td></tr>
  </tbody>
</table>




**Table 1.** Top 10 upregulated genes under heat stress

<table>
  <thead>
    <tr>
      <th>Gene ID</th>
      <th>Gene Name</th>
      <th>baseMean</th>
      <th>log2FoldChange</th>
      <th>Adjusted p-value</th>
      <th>Description</th>
      <th>COG category</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>NJAPG00000028692</td><td>-</td><td>248.19</td><td>-5.96</td><td>1.77e-19</td><td>Belongs to the peptidase A1 family</td><td>O</td></tr>
    <tr><td>NJAPG00000018123</td><td>-</td><td>503.66</td><td>-3.67</td><td>3.35e-18</td><td>nucleobase-ascorbate transporter</td><td>F</td></tr>
    <tr><td>NJAPG00000026511</td><td>CUC1</td><td>1228.31</td><td>-2.73</td><td>6.54e-13</td><td>Protein CUP-SHAPED COTYLEDON</td><td>K</td></tr>
    <tr><td>NJAPG00000026491</td><td>-</td><td>169.01</td><td>-4.05</td><td>2.37e-12</td><td>-</td><td>-</td></tr>
    <tr><td>NJAPG00000050892</td><td>-</td><td>285.00</td><td>-5.62</td><td>9.81e-12</td><td>ABC transporter A family member</td><td>I</td></tr>
    <tr><td>NJAPG00000001990</td><td>-</td><td>283.62</td><td>-2.61</td><td>9.81e-12</td><td>-</td><td>-</td></tr>
    <tr><td>NJAPG00000031274</td><td>PDR8</td><td>319.38</td><td>-2.94</td><td>1.32e-11</td><td>Belongs to the ABC transporter superfamily. ABCG family. PDR (TC 3.A.1.205) subfamily</td><td>Q</td></tr>
    <tr><td>NJAPG00000016690</td><td>-</td><td>181.56</td><td>-6.33</td><td>2.93e-11</td><td>WRKY Transcription Factor</td><td>K</td></tr>
    <tr><td>NJAPG00000017525</td><td>-</td><td>136.80</td><td>-4.06</td><td>4.20e-11</td><td>Remorin-like</td><td>S</td></tr>
    <tr><td>NJAPG00000059133</td><td>-</td><td>907.90</td><td>-3.39</td><td>4.05e-11</td><td>deSI-like protein At4g17486</td><td>S</td></tr>
  </tbody>
</table>


**Table 2.** Top 10 downregulated genes under heat stress

The heatmap shown below displays the normalized and scaled expression profiles of the top 10 upregulated and top 10 downregulated genes (see Table 1 and Table 2). Each row represents a gene, and each column corresponds to one of the six RNA-seq samples. Expression values have been z-score normalized across samples to emphasize expression patterns.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/10_diff_expression/heatmap.png?raw=true" />
</p>

**Figure 4**. Heatmap of the top differentially expressed genes under heat stress

The clustering of samples shows a clear separation between control and heat-treated conditions, indicating a strong and consistent transcriptional response to heat stress. Genes upregulated under heat stress (e.g., heat shock protein 70, cell division cycle protein 48) show higher expression in treatment samples (red), while downregulated genes (e.g., WRKY transcription factor, nucleobase-ascorbate transporter) show lower expression (blue). This pattern reflects elevated expression of stress-related proteins and reduced expression of regulatory genes in response to heat.



