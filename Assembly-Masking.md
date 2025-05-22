The softmasking process was done in two ways. First, based on the polished assembly a custom library for detecting repeats was created using `BuildDatabase` and `RepeatModeler`. This library was then used with `RepeatMasker` to identify and mask repetitive elements in the assembly. On the other hand, the `Bryophyta` library from Dfam was used directly with `RepeatMasker`. The results from both approaches were then compared to assess repeat content coverage.

[Custom Library script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/05_masking/01_custom_library.sh) | [Masking with custom library script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/05_masking/02_masking.sh) | [Masking with `Bryophyta` library script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/05_masking/03_species.sh)

## Repeat masking comparison

The pie charts show that the custom library was better than the Bryophyta library at identifying repetitive elements. It detected and masked several categories, such as retroelements, DNA transposons, simple repeats, and unclassified repetitive sequences, which together make up about 20% of the genome. In contrast, the Bryophyta library masked less than 3.5% in total, which is lower than expected for a plant genome, suggesting that this library is not suitable for Niphotricum japonicum.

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

In total, the custom library detected 1311 repeat families, and the Bryophyta library detected 1332. A total of 1129 families were shared between both methods. The custom library identified 182 families not found by the Bryophyta library, while 203 families were exclusive to the Bryophyta library (see Table 1).

The custom library produced entries such as rnd-1_family-* and ltr-1_family-*, which are de novo predictions not present in public repeat databases. In contrast, the Bryophyta library detected several known plant repeat families and simple repeat motifs.

The custom library approach not only allowed the detection of more families in categories like Retroelements (9.07%), DNA transposons (2.19%), and unclassified sequences (9.99%), but also masked a much larger portion of the genome (22.14% vs 3.14%). Considering its broader coverage and inclusion of repeat families specific to the assembly, the repeat masking produced with the custom library will be used for all downstream analyses.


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



