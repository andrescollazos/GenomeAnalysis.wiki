The softmasking process was done in two ways. First, a custom repeat library was created using `BuildDatabase` and `RepeatModeler` based on the polished assembly. This library was then used with `RepeatMasker` to identify and mask repetitive elements. In parallel, the `Bryophyta` library from Dfam was used directly with `RepeatMasker` for comparison. The results from both approaches were then compared to assess repeat content coverage.

[Custom Library script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/05_masking/01_custom_library.sh) | [Masking with custom library script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/05_masking/02_masking.sh) | [Masking with `Bryophyta` library script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/05_masking/03_species.sh)

## Repeat masking comparison

Pie charts shown below indicate that the custom library identified a greater variety and proportion of repetitive elements. The most prominent categories were retroelements and unclassified sequences, together covering nearly 20% of the genome. In contrast, the `Bryophyta` library masked less than 3.5% in total, missing most unclassified and retroelement regions.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/05_masking/pie_chart_comparison.png?raw=true" />
</p>

**Figure 1.** Genome composition by repeat type using the custom and `Bryophyta` libraries.

The bar plot shown below highlights the difference in coverage between the two methods. The custom library consistently detected more content across all categories, especially in retroelements, DNA transposons, and unclassified repeats.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/05_masking/bar_plot.png?raw=true" />
</p>

**Figure 2.** Comparison of masked repeat content by category.

## Repeat family overlap between masking methods

In total, 1311 repeat families were detected with the custom library and 1332 with the Bryophyta library. Of these, 1129 families were shared between both methods. The custom library identified 182 families not found in the Bryophyta set, while 203 families were exclusive to the Bryophyta library. (See table 1)

The custom library produced entries such as rnd-1_family-* and ltr-1_family-*, which are de novo predictions not present in public repeat databases. In contrast, the Bryophyta library detected several known plant repeat families and simple repeat motifs.

The custom approach not only detected more families in categories like Retroelements (9.07%), DNA transposons (2.19%), and unclassified sequences (9.99%), but also masked a much larger portion of the genome (22.14% vs 3.14%). Given its broader coverage and inclusion of assembly-specific repeat families, the custom repeat masking will be used for all downstream analyses.


<table>
  <thead>
    <tr>
      <th>Metric</th>
      <th>Count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Total families (custom)</td>
      <td>1311</td>
    </tr>
    <tr>
      <td>Total families (Bryophyta)</td>
      <td>1332</td>
    </tr>
    <tr>
      <td>Shared families</td>
      <td>1129</td>
    </tr>
    <tr>
      <td>Exclusive to custom</td>
      <td>182</td>
    </tr>
    <tr>
      <td>Exclusive to Bryophyta</td>
      <td>203</td>
    </tr>
  </tbody>
</table>

**Table 1.** Repeat family counts and overlap



