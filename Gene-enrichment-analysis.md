To identify overrepresented biological processes among the genes differentially expressed under heat stress, GO terms from the `eggNOG-mapper` functional annotation and significant DEGs from `DESeq2`  ($padj < 0.05$ and $|log2FC| > 1$) were used to perform a gene enrichment analysis with `GOStats`. The results were then processed with `rrvgo` to reduce redundancy among GO terms and aid visualization


[Gene enrichment analysis script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/12_gene_enrichment/gene_enrichment.R)

Out of 3,347 GO terms tested, 24 were significantly enriched ($p < 0.05$). These include processes such as 'defense response', 'regulation of response to stress', 'cellular response to acid chemical', 'response to fungus', and 'cellular response to auxin stimulus', which reflect key biological adaptations to heat stress. The full list of enriched terms is provided [here](https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/12_gene_enrichment/gostats_enrichment.csv).

The scatterplot highlights semantically grouped enriched GO terms. A dense cluster of overlapping stress-related processes is observed in the bottom-left, including 'cellular response to acid chemical', 'cellular response to auxin stimulus', 'regulation of response to stress', and 'defense response'. Considering that auxin is a key regulator in plants, this suggests a coordinated hormone and defense regulation. On the right, a separate group including 'response to fungus' and 'biological process involved in interspecies interaction' may reflect how heat stress activates parts of the immune system that are typically used against pathogens, showing cross-talk between abiotic and biotic stress responses. The term 'morphogenesis of a branching structure' appears in isolation. Morphogenesis is the biological process that governs the shape and structure of organisms or tissues, and its enrichment suggests that heat stress may also affect developmental programs.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/12_gene_enrichment/scatter_plot.png?raw=true" />
</p>

**Figure 1.** Scatterplot of enriched GO terms based on semantic similarity.

The heatmap shown below depicts pairwise semantic similarity between all 24 enriched GO terms. Redder cells indicate higher similarity between terms, while blue represents low similarity. In the bottom-right, a cluster includes 'cellular response to acid chemical' and 'cellular response to auxin stimulus'. Another cluster links 'defense response' and 'regulation of response to stress'. A group formed by 'defense response', 'response to fungus', and 'biological process involved in interspecies interaction' also shows similarity. 'Morphogenesis of a branching structure' appears clearly isolated, reflecting its distinct functional role in the heat stress response. These groupings are consistent with the spatial arrangement observed in the scatterplot.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/12_gene_enrichment/heat_map.png?raw=true" />
</p>

**Figure 2.** Heatmap of pairwise similarity eetween enriched GO terms.

The treemap shown below displays the 24 enriched GO terms grouped by semantic similarity, with each color representing a different functional cluster. The results indicate that heat stress triggers a broad and coordinated stress response. Several enriched terms are related to defense, including responses to fungi and other organisms, suggesting that heat activates pathways commonly used in pathogen defense. Enrichment in hormone-related processes, especially those involving auxin and jasmonic acid, suggests hormonal reprogramming as part of the response. Auxin is closely linked to growth (Batista-Silva et al., 2024), while jasmonic acid is involved in both stress and defense (Han et al., 2023), suggesting that heat modulates these signals to balance growth and protection. The enrichment of terms like regulation of response to stress and defense response implies that control over stress-related gene expression is part of the response. Finally, enrichment in terms related to morphogenesis and shoot architecture suggests that heat stress may also affect development, possibly helping the plant adjust its form under high temperatures.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/12_gene_enrichment/treemap.png?raw=true" />
</p>


**Figure 3.** Treemap of enriched GO terms grouped by functional similarity under heat stress



