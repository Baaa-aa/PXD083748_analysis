# Reanalysis of baicalin-treated *E. coli* proteomics (PXD083748)

A reproducible reanalysis of a public DIA proteomics dataset, written as a university coursework project
(Proteomic Analysis, UCT Prague).

## What is analysed

*Escherichia coli* was exposed for 2 h to the  flavonoid **baicalin**, which inhibits biofilm formation. Concentrations are expressed relative to the MBIC (minimum biofilm inhibitory
concentration, 64 mg/mL in the original study).

| Group | Baicalin | Runs |
|---|---|---|
| Control | 0 | E1–E4 |
| ½ MBIC | 32 mg/mL | C1–C4 |
| 2× MBIC | 128 mg/mL | A1–A4 |

Four biological replicates per group, 12 LC-MS runs, Orbitrap, DIA.

The only input is the DIA-NN report (`*.parquet`). Raw files and the spectral library are not
included. The dataset comes from **PXD083748**, published by
[Wei et al. 2026, *BMC Microbiology*](https://doi.org/10.1186/s12866-026-05706-0).

## Pipeline

1. **Filtering** — precursor and protein-group q-values ≤ 0.01 (run-specific), contaminants removed
2. **Quality control** — identifications per sample, log2 intensity distributions, missing values and their relation to abundance, sample correlation, PCA. No sample was excluded.
3. **Preprocessing** — valid-value filter (≥ 3 of 4 replicates in at least one group), median centering, imputation restricted to protein groups missing in an entire group
4. **Differential analysis** — `limma` linear model (one coefficient per group), empirical Bayes with, three predefined contrasts plus an F-test. Significance: BH-adjusted p < 0.05 **and** |log2FC| ≥ log2(1.5).
5. **Visualisation** — volcano plots, heatmap of significant proteins (row z-scores), tile summary of the top hits.
6. **Functional analysis** — over-representation analysis (GO biological process) with`clusterProfiler` and `org.EcK12.eg.db`, using all tested protein groups as the background, and redundant terms removed.

## Main results

- **662** protein groups change at 2× MBIC vs control (382 up / 280 down) and **231** at ½ MBIC
  (149 / 82). 1 433 differ between any groups by the F-test.
- The strongest and most significant changes are **decreases in flagellar and chemotaxis proteins**
- Enrichment confirms **chemotaxis and flagellar assembly** as the dominant decreased processes in all
  three contrasts.

## Repository layout

```
analysis.qmd                 the entire analysis
pixi.toml / pixi.lock        environment definition
data/                        DIA-NN report, log, stats, sample table
figures/                     generated figures (PNG)
results/                     limma_results.tsv, GO.tsv
report.pdf                   written report in Czech
```

## Setup

The environment is managed with [pixi](https://pixi.sh).

```bash
pixi install
```

Two Bioconductor annotation packages have to be installed separately:

```bash
pixi run R -e 'BiocManager::install(c("GO.db", "org.EcK12.eg.db"), ask = FALSE, update = FALSE)'
```

## Running

```bash
pixi run quarto render analysis.qmd
```

This runs the whole analysis in a fresh R session and produces `analysis.html` together with all
figures in `figures/` and tables in `results/`.


## Notes

- The written report is in Czech (it was requested in the assignment), code comments and this README are in English.
- Analysis decisions (q-value thresholds, normalisation, imputation, contrasts, cutoffs, enrichment
  background) are justified in the report's Methods section.
