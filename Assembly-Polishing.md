Illumina DNA reads were mapped to the raw assembly and then used with Pilon to polish the assembly and correct sequencing errors. The polished assembly was evaluated using QUAST to compare it with the [raw assembly](https://github.com/andrescollazos/GenomeAnalysis/wiki/Raw-genome-assembly), and BUSCO with the `embryophyta_odb10` land plants database to assess biological completeness.

[Polishing script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/03_polishing/03_polishing.sh) | [QUAST script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/04_evaluation/02_BUSCO_polished_assembly.sh) | [BUSCO script](https://github.com/andrescollazos/GenomeAnalysis/blob/main/code/04_evaluation/03_QUAST_polished_assembly.sh)

## QUAST results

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
      <td>Total number of contigs in the assembly file.</td>
    </tr>
    <tr>
      <td># contigs (reported)</td>
      <td>45</td>
      <td>QUAST reports only contigs ≥500 bp by default.</td>
    </tr>
    <tr>
      <td>Total length (≥0 bp)</td>
      <td>16,982,810 bp</td>
      <td>Combined size of all contigs.</td>
    </tr>
    <tr>
      <td>Total length</td>
      <td>16,976,245 bp</td>
      <td>Combined size of all contigs (≥500 bp).</td>
    </tr>
    <tr>
      <td>N50</td>
      <td>2,063,735 bp</td>
      <td>At least half of the assembly is in contigs this size or longer.</td>
    </tr>
    <tr>
      <td>L50</td>
      <td>3</td>
      <td>Only 3 contigs make up half of the assembly.</td>
    </tr>
    <tr>
      <td>L75</td>
      <td>5</td>
      <td>Only 5 contigs make up 75% of the assembly.</td>
    </tr>
    <tr>
      <td>Longest contig</td>
      <td>4,655,349 bp</td>
      <td>One contig spans over 4.6 Mb, showing high continuity.</td>
    </tr>
    <tr>
      <td>GC content</td>
      <td>41.93%</td>
      <td>Matches expected GC content for eukaryotic DNA.</td>
    </tr>
    <tr>
      <td># N’s</td>
      <td>0</td>
      <td>No unresolved bases in the assembly.</td>
    </tr>
  </tbody>
</table>
<p><strong>Table 1.</strong> QUAST results for the polished assembly.</p>

Polishing improved a few assembly metrics. The total length (contigs ≥500 bp) increased from 16,944,787 bp to 16,976,245 bp, and the longest contig increased from 4,646,290 bp to 4,655,349 bp. The N50 also rose slightly, from 2,059,766 bp to 2,063,735 bp, and the GC content shifted from 42.1% to 41.93%. The number of contigs ≥1000 bp and the L50/L75 values remained unchanged. No gaps (N’s) were introduced during polishing.

## BUSCO Results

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
      <td>Total BUSCO groups searched</td>
      <td>1614</td>
      <td>Total genes from the <code>embryophyta_odb10</code> database used for assessment.</td>
    </tr>
    <tr>
      <td>Complete BUSCOs (C)</td>
      <td>152 (9.4%)</td>
      <td>BUSCOs completely found in the assembly.</td>
    </tr>
    <tr>
      <td>Complete and single-copy BUSCOs</td>
      <td>146 (9.0%)</td>
      <td>Complete BUSCOs present only once.</td>
    </tr>
    <tr>
      <td>Complete and duplicated BUSCOs</td>
      <td>6 (0.4%)</td>
      <td>Complete BUSCOs found more than once.</td>
    </tr>
    <tr>
      <td>Fragmented BUSCOs (F)</td>
      <td>7 (0.4%)</td>
      <td>BUSCOs partially recovered.</td>
    </tr>
    <tr>
      <td>Missing BUSCOs (M)</td>
      <td>1455 (90.2%)</td>
      <td>BUSCOs not detected in the assembly.</td>
    </tr>
    <tr>
      <td>BUSCOs with internal stop codons</td>
      <td>5</td>
      <td>Complete BUSCOs that contain internal stop codons.</td>
    </tr>
    <tr>
      <td>Number of contigs</td>
      <td>48</td>
      <td>Total contigs in the assembly.</td>
    </tr>
    <tr>
      <td>Number of scaffolds</td>
      <td>48</td>
      <td>No scaffolding applied; same as contigs.</td>
    </tr>
    <tr>
      <td>Total length (≥ 0 bp)</td>
      <td>16,981,810 bp</td>
      <td>Combined size of all contigs, including those shorter than 500 bp.</td>
    </tr>
  </tbody>
</table>
<p><strong>Table 2.</strong> BUSCO results for the polished assembly.</p>

The BUSCO results show low completeness, with only 9.4% of the 1614 expected genes detected in the polished assembly. Most were missing (90.2%), and only a few were fragmented (0.4%). The low score suggests that while the assembly is structurally consistent, it still lacks much of the expected gene content for land plants.
