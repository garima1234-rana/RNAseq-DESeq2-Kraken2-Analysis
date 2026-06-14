# RNAseq-DESeq2-Kraken2-Analysis
RNA-seq analysis pipeline including quality control, contamination screening, alignment, differential expression analysis, and visualization.

## Project Overview

This project analyzes RNA-seq data from:

- Control samples (n=3)
- Treatment samples (n=3)

Workflow includes:

1. Quality assessment using FastQC
2. Contamination analysis using Kraken2
3. Read alignment
4. Read counting
5. Differential expression analysis using DESeq2
6. Visualization of results

## Samples

| Group | Samples |
|---------|---------|
| Control | C1, C2, C3 |
| Treatment | T1, T2, T3 |

## Tools Used

- FastQC
- Kraken2
- HISAT2/STAR (whichever you used)
- featureCounts
- DESeq2
- R

## Results

### FastQC

Quality reports are available in `/fastqc_reports`.

### Kraken2

Contamination reports are available in `/kraken2_results`.

### Differential Expression

Results are stored in `/deseq2`.

### Visualizations

- PCA Plot
- Volcano Plot
- MA Plot
