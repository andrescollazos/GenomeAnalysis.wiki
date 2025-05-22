To identify overrepresented biological processes among the genes differentially expressed under heat stress, GO terms from the `eggNOG-mapper` functional annotation and significant DEGs from `DESeq2`  (padj < 0.05 and |log2FC| > 1) were used to perform a gene enrichment analysis with `GOStats`. The results were then processed with `rrvgo` to reduce redundancy among GO terms and aid visualization


[Gene enrichment analysis script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/12_gene_enrichment/gene_enrichment.R)

Out of 3,347 GO terms tested, 24 were significantly enriched (p < 0.05). These include processes such as _defense response_, _regulation of response to stress_, _cellular response to acid chemical_, _response to fungus_, and _cellular response to auxin stimulus_, which reflect biological adaptations to heat stress. The full list of enriched terms is provided [here](https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/12_gene_enrichment/gostats_enrichment.csv).

The scatterplot shows groups of semantically related GO terms.  In the bottom-left, there is a dense cluster of overlapping stress-related processes, such as _cellular response to acid chemical_, _cellular response to auxin stimulus_, _regulation of response to stress_, and _defense response_. Since auxin is an important regulator in plants, this cluster suggests a coordinated response between hormone signaling and stress defense. On the right, there is a separate group with terms like _response to fungus_ and _biological process involved in interspecies interaction_. This may indicates that heat activates parts of the immune system that are usually used against pathogens, showing a link between responses to abiotic and biotic stress. The term _morphogenesis of a branching structure_ appears alone. This biological process controls the structure of organisms or tissues, and its enrichment suggests that heat may also affect developmental processes.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/12_gene_enrichment/scatter_plot.png?raw=true" />
</p>

**Figure 1.** Scatterplot of enriched GO terms based on semantic similarity.

The heatmap shows how similar the 24 enriched GO terms are to each other. Red means terms are closely related, while blue means that they are not. In the bottom right, there is a cluster that includes _cellular response to acid chemical_ and _cellular response to auxin stimulus_.  Another cluster links _defense response_ and _regulation of response to stress_.  A separate group, formed by _defense response_, _response to fungus_, and _biological process involved in interspecies interaction_, also shows  similarity. In contrast, _morphogenesis of a branching structure_ is clearly set apart, which suggests that it has a distinct role in the heat stress response. These groupings are consistent with the spatial arrangement seen in the scatterplot.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/12_gene_enrichment/heat_map.png?raw=true" />
</p>

**Figure 2.** Heatmap of pairwise similarity eetween enriched GO terms.

The treemap displays the enriched GO terms grouped by semantic similarity, with each color representing a different functional cluster. The results indicate that heat stress triggers a broad and coordinated stress response. Several enriched terms are related to defense, including responses to fungi and other organisms, suggesting that heat activates pathways commonly used in pathogen defense. Enrichment in hormone-related processes, especially those involving auxin and jasmonic acid, suggests that the response includes changes in hormone signaling. Auxin is closely linked to growth (Batista Silva et al., 2024), while jasmonic acid is involved in both stress and defense responses (Han et al., 2023), indicating that heat modulates these signals to balance growth and protection. The presence of terms like regulation of response to stress and defense response highlights the importance of gene expression control in managing heat stress. Finally, enrichment in terms related to morphogenesis and shoot architecture suggests that heat stress may also influence development, possibly helping the plant adjust its form under high temperatures.


<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/12_gene_enrichment/treemap.png?raw=true" />
</p>


**Figure 3.** Treemap of enriched GO terms grouped by functional similarity under heat stress



