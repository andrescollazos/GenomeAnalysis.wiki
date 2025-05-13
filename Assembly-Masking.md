The masking process was done in two ways. First, a custom repeat library was created using `BuildDatabase` and `RepeatModeler` based on the polished assembly. This library was then used with `RepeatMasker` to identify and mask repetitive elements. In parallel, the `Bryophyta` library from Dfam was used directly with `RepeatMasker` for comparison. The results from both approaches were then compared to assess repeat content coverage.

[Custom Library script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/05_masking/01_custom_library.sh) | [Masking with custom Library](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/05_masking/02_masking.sh) | [Masking with `Bryophyta` library](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/05_masking/03_species.sh)

## Repeat Masking Comparison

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




