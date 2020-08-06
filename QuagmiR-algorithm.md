The `motif` will have the following structure:
  ```
  >miRNA_name miRNA_motif
  miRNA_consensus_sequence

  >hsa-miR-21-5p       TTATCAGACTGAT
  TAGCTTATCAGACTGATGTTGA
  ```
where `miRNA_motif` will be the unique n-mer sequence that characterizes the uniquely the miRNA, and `miRNA_consensus_sequence` the canonical sequence of the miRNA we are comparing all isomiR to.

_The following graph represents the percentage of unique motifs that can be generated from miRBase using different n-mer motif sequences in the center:_
![miRBase coverage](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/coverage.png)