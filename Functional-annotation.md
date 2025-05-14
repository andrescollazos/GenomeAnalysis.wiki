The predicted protein-coding genes from the [structural annotation](Structural-Annotation) were functionally annotated using `eggNOG-mapper`, which assigns orthologous groups, functional descriptions, and high-level ontology terms based on the eggNOG database.

[Functional annotation script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/08_functional_annotation/02_eggnomapper.sh)

<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>Count</th>
      <th>% of annotated proteins</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Predicted proteins (from mRNA transcripts)</td>
      <td>3225</td>
      <td>100%</td>
    </tr>
    <tr>
      <td>Predicted genes</td>
      <td>2932</td>
      <td>–</td>
    </tr>
    <tr>
      <td>Proteins with at least one annotation	</td>
      <td>1725</td>
      <td>53.5%</td>
    </tr>
    <tr>
      <td>With COG functional category</td>
      <td>1603</td>
      <td>49.7%</td>
    </tr>
    <tr>
      <td>With Gene Ontology (GO) terms</td>
      <td>698</td>
      <td>21.6%</td>
    </tr>
    <tr>
      <td>With Enzyme Commission (EC) numbers</td>
      <td>373</td>
      <td>11.6%</td>
    </tr>
    <tr>
      <td>With KEGG orthologs</td>
      <td>901</td>
      <td>27.9%</td>
    </tr>
  </tbody>
</table>

**Table 1.** Summary of functional annotation results from `eggNOG-mapper`.

Over half of the predicted proteins (53.5%) received at least one functional annotation. Most annotations were linked to COG categories, followed by KEGG orthologs and GO terms, providing a broad overview of potential protein functions.

Most proteins assigned to a COG category were classified as function unknown (S, 484), showing that a large part of the predicted proteins still lacks clear functional information. Transcription (K, 115), signal transduction (T, 109), and metabolism-related categories like carbohydrate (G, 75) and amino acid metabolism (E, 42) were also common. Only a few proteins were associated with defense mechanisms (V, 9), and others such as extracellular structures (W) and nuclear structure (Y) had no representation.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/08_functional_annotation/cog_classification.png?raw=true" />
</p>

**Figure 1.** COG Functional classification distribution

Although a protein can have multiple GO terms, each term belongs exclusively to one GO ontology category. As shown in Figure 2, among the 698 predicted proteins with GO annotations, Biological Process was the most represented, followed by Cellular Component and Molecular Function. A small number of terms remained unclassified.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/08_functional_annotation/go_levels_dist.png?raw=true" />
</p>

**Figure 2.** GO ontology category distribution
