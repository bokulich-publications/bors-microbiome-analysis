# Bors Microbiome Analysis

Analysis notebooks and curated input tables for the traditional Romanian bors fermentation microbiome study.

## Repository Map

| Path | Contents |
| --- | --- |
| `metadata-feature-tables/` | Metadata and feature-table exports used by the analysis notebooks. |
| `alpha-beta-diversity/` | 16S and ITS alpha-diversity and beta-diversity notebooks, including statistical tests, PCoA plots, and Procrustes comparisons. |
| `differential-abundance/` | ANCOM-BC2 notebooks for household vs commercial comparisons and culture-dependent vs culture-independent 16S comparisons. |
| `taxonomy-sankeys/` | 16S/ITS taxonomy core-score calculations and Sankey plotting workflow. |
| `networks/` | Sparse correlation network workflow for combined 16S and ITS features. |
| `per-sample-comparisons/` | Per-sample comparison notebook with clustering and sample-level visual summaries. |

## Data Tables

The `metadata-feature-tables/` directory contains the portable tables most useful for navigating the analyses:

| File | Description |
| --- | --- |
| `metadata_ITS_16S_with_alpha-div_metrics.tsv` | Combined metadata table with alpha-diversity metrics for ITS and 16S samples. |
| `16S/feature_table_16S_OTU_species.tsv` | 16S feature table collapsed or labelled at species level. Rows are samples and columns are taxa. |
| `16S/culture_dependent_data_16S.tsv` | Culture-dependent 16S bacterial observations used for comparison with sequencing-derived features. |
| `16S/core_score_prevalence_abundance_16S_df.xlsx` | 16S prevalence, mean abundance, and combined core-score table for all, household, and commercial samples. |
| `ITS/feature_table_ITS_OTU_species.tsv` | ITS feature table collapsed or labelled at species level. Rows are samples and columns are taxa. |
| `ITS/culture_dependent_data_ITS.tsv` | Culture-dependent fungal/yeast observations used for comparison with sequencing-derived ITS features. |
| `ITS/core_score_prevalence_abundance_ITS_df.xlsx` | ITS prevalence, mean abundance, and combined core-score table for all, household, and commercial samples. |

## License

See `LICENSE`.

## Citation

Please cite the following publication: xxx