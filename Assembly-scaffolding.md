To improve the contiguity of the polished assembly, Hi-C clean reads were mapped to it and used as input for the scaffolding process with Yahs. After scaffolding, Juicer was employed to generate Hi-C contact maps, which were visualized with Juicebox. Finally, the scaffolded assembly was evaluated using QUAST to assess structural improvements over the polished assembly.

[HiC mapping script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/11_hic_scaffolding/01_hic_mapping.sh) | [Scaffolding script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/11_hic_scaffolding/02_scaffolding.sh) | [Juicer script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/11_hic_scaffolding/03_juicer.sh) | [QUAST script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/11_hic_scaffolding/04_evaluation.sh)

Scaffolding with Yahs significantly improved the assembly contiguity. The number of contigs decreased from 45 (≥500 bp) in the polished assembly to 38, and the N50 increased from ~2.06 Mb to ~11.04 Mb, with the largest scaffold reaching 11,037,368 bp. The L50 also improved to 1, meaning that the largest scaffold alone now makes up at least half of the assembly length. Total length increased slightly from 16,976,245 bp to 16,977,245 bp, and GC content remained stable at 41.93%. A low number of gaps were introduced during scaffolding, with 5.89 Ns per 100 kbp. (Table 1)


<table>
  <thead>
    <tr>
      <th>Metric</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td># contigs (≥0 bp)</td>
      <td>41</td>
    </tr>
    <tr>
      <td># contigs (≥500 bp)</td>
      <td>38</td>
    </tr>
    <tr>
      <td>Total length (≥0 bp)</td>
      <td>16,982,810 bp</td>
    </tr>
    <tr>
      <td>Total length (≥500 bp)</td>
      <td>16,977,245 bp</td>
    </tr>
    <tr>
      <td>N50</td>
      <td>11,037,368 bp</td>
    </tr>
    <tr>
      <td>L50</td>
      <td>1</td>
    </tr>
    <tr>
      <td>L75</td>
      <td>2</td>
    </tr>
    <tr>
      <td>Longest contig</td>
      <td>11,037,368 bp</td>
    </tr>
    <tr>
      <td>GC content</td>
      <td>41.93%</td>
    </tr>
    <tr>
      <td># N’s</td>
      <td>5.89</td>
    </tr>
  </tbody>
</table>

**Table 1.** QUAST results for the polished assembly.

The Hi-C contact map shown below displays two large scaffolds, Scaffold_1 and Scaffold_2, both with strong interaction signals along their diagonals. This suggests that the sequences within each scaffold are well-ordered. **However, the presence of two large scaffolds and several smaller ones, instead of a single continuous scaffold, indicates that chromosome 3 was not fully assembled into one unit**. This likely reflects a breakpoint in the Hi-C contact data, possibly due to low interaction frequency or ambiguous alignment in that region.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/11_scaffolding/hic_map.png?raw=true" />
</p>

**Figure 1.** Hi-C contact map for the scaffolded assembly.

While Scaffold_1 likely represents the majority of chromosome 3 (~65%), given its high continuity and strong interaction signal, Scaffold_2 could not be connected to it during scaffolding and remains as a separate unit. Despite this, the assembly shows marked structural improvement, and further manual curation could help resolve the fragmentation.



