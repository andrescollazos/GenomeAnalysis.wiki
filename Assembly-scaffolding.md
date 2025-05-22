To improve the contiguity of the polished assembly, Hi-C clean reads were mapped to it and used as input for the scaffolding process with Yahs. After scaffolding, Juicer was employed to generate Hi-C contact maps, which were visualized with Juicebox. Finally, the scaffolded assembly was evaluated using QUAST to assess structural improvements over the polished assembly.

[HiC mapping script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/11_hic_scaffolding/01_hic_mapping.sh) | [Scaffolding script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/11_hic_scaffolding/02_scaffolding.sh) | [Juicer script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/11_hic_scaffolding/03_juicer.sh) | [QUAST script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/11_hic_scaffolding/04_evaluation.sh)

Scaffolding with Yahs significantly improved the assembly contiguity. The number of contigs decreased from 45 (≥500 bp) in the polished assembly to 38, and the N50 increased from ~2.06 Mb to ~11.04 Mb, which is the size of the largest scaffold. The L50 also improved from 3 to 1, meaning that only one scaffold makes up half of the assembly length. The total length increased slightly from 16,976,245 bp to 16,977,245 bp, and the GC content remained the same. Finally, scaffolding introduced 5.89 gaps per 100 kbp. (Table 1)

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

The Hi-C contact map below shows two large scaffolds, Scaffold 1 and Scaffold 2, with high color intensity along their diagonals. This suggests that the sequences of each scaffold are likely well ordered. However, the fact that the chromosome is splited across two main scaffolds, along with several smaller ones, clearly indicates that the assembly was not completely joined together as expected. This may be due to a low interaction frequency or uncertainty in the alignment.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/11_scaffolding/hic_map.png?raw=true" />
</p>

**Figure 1.** Hi-C contact map for the scaffolded assembly.

While the first scaffold covers about 65% of the length of chromosome 3 with a strong interaction signal (high color intensity), the second scaffold could not be connected to it and remains as a separate unit. Despite this, the scaffolded assembly shows structural improvements, and further manual curation could help resolve the fragmentation.