# LL Remodeling Final Submission Data Package

Created: 2026-06-27T00:32:56

This folder contains CSV source data used for the final LL-remodeling manuscript submission. It is organized for GitHub sharing. No ZIP archive is included.

## Folders

- `analysis_data/`: CSVs grouped by analysis type.
- `main_figure_csvs/`: CSVs grouped by main figures 1-7.
- `supplementary_figure_csvs/`: CSVs grouped by supplementary figures S1-S15.
- `supplementary_table_csvs/`: final supplementary table CSVs and source table CSVs.
- `package_metadata/`: copied package/source-origin manifests when available.

## Manifest files

- `DATA_PACKAGE_MANIFEST.csv`: original source path, packaged path, file size, row estimate and SHA-256 checksum.
- `DATA_PACKAGE_SUMMARY.csv`: file counts by folder/category.

File names include a short hash prefix to prevent duplicate names from overwriting each other while preserving the original readable filename. Some files appear in more than one folder because the same CSV supports an analysis, a figure and/or a table.
