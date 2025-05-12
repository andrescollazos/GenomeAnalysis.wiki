The assembly of chromosome 3 was done using Flye v2.9.5 with Nanopore reads. [Click here to see the script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/02_genome_assembly/02_genome_assembly_flye.sh)

* [Statistics from Flye](#assembly-statistics-from-flye)
* [QUAST evaluation](#quast)


## Assembly statistics from Flye

### Total contigs: 48
This is the number of separate DNA sequences in the assembly. In this case, the assembly resulted in 48 contigs, meaning chromosome 3 was split into 48 continuous parts.
### Total length: 16,950,341 bp
This the combined size of all contigs in the assembly. Here, the total length is 16,950,341 base pairs, which reflects the assembled portion of chromosome 3.
### N50: 2,059,766 bp
At least half of the assembly is made up of contigs that are 2 Mb or longer. This suggests the assembly has good continuity, with several long contigs covering large parts of chromosome 3.
### Longest contig: 4,646,290 bp
Longest contig shows that one contig spans over 4.6 Mb, which is a strong indicator that large regions of chromosome 3 were assembled without breaks.
### Mean coverage: 577×
Each base in the assembly was supported, on average, by 577 reads, meaning the depth was very high. This reduces the chance of errors, improves consensus accuracy, and increases confidence in the assembled sequence.
### Circular contigs: 1 identified
Circular contigs are sequences where the assembler detected a loop. In this assembly, only one contig was marked as circular, which may indicate a circular element like a plasmid or organellar DNA, or an assembly artifact.
### Coverage range: from 114× to 894×
This variation may reflect differences in copy number, repetitive regions, or potential contamination.

### AGB graph of the largest contig

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/02_assembly/contig_10.png?raw=true" />
</p>


Figure 1. Graph view of contig_10 showing the path used by Flye to construct the contig from the assembly graph.

## QUAST evaluation

QUAST was used on the raw unpolished assembly to evaluate its structural quality before polishing. This allowed a baseline assessment of contiguity, length, and potential misassemblies to be obtained.

[Click here to see the script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/04_evaluation/01_QUAST_unpolished_assembly.sh)

<table>
  <thead>
    <tr>
      <th>Metric</th>
      <th>Value</th>
      <th>Explanation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td># contigs (≥ 0 bp)</td>
      <td>48</td>
      <td>Total contigs in the assembly file.</td>
    </tr>
    <tr>
      <td># contigs (reported)</td>
      <td>45</td>
      <td>Only contigs ≥500 bp are reported by default.</td>
    </tr>
    <tr>
      <td>Total length</td>
      <td>16,944,787 bp</td>
      <td>Combined size of all contigs (≥500 bp).</td>
    </tr>
    <tr>
      <td>N50</td>
      <td>2,059,766 bp</td>
      <td>Half the assembly is in contigs this size or longer.</td>
    </tr>
    <tr>
      <td>L50</td>
      <td>3</td>
      <td>Three contigs make up 50% of the assembly.</td>
    </tr>
    <tr>
      <td>L75</td>
      <td>5</td>
      <td>Five contigs make up 75% of the assembly.</td>
    </tr>
    <tr>
      <td>Longest contig</td>
      <td>4,646,290 bp</td>
      <td>Longest contig spans over 4.6 Mb.</td>
    </tr>
    <tr>
      <td>GC content</td>
      <td>42.1%</td>
      <td>Expected for eukaryotic DNA.</td>
    </tr>
    <tr>
      <td># N’s</td>
      <td>0</td>
      <td>No unresolved bases.</td>
    </tr>
  </tbody>
</table>

**Table 1**. Statistics from QUAST

### The cumulative length plot

The cumulative length plot shown below visually confirms the trends reported in the summary table. A steep initial rise indicates that the largest contigs account for most of the genome, with the curve flattening around contig 5 and leveling off just below 17 Mbp. The contig size at 50% genome coverage is around 2 Mb, matching the reported N50. Toward the right, the curve flattens gradually, showing that smaller contigs contribute little, which is consistent with high contiguity and low fragmentation.

<p align="center">
  <img src="https://github.com/andrescollazos/GenomeAnalysis/blob/results/docs/images/02_assembly/cumulative_length.png?raw=true" />
</p>

Figure 2. Cumulative lenght plot of the raw assembly



