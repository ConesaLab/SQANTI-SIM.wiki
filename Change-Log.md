# Changelog

All notable changes to this project will be documented in this file.

## SQANTI-SIM (development version)

## SQANTI-SIM 0.3.1 (25/09/2025)

### Changed
- PBSIM3 now runs inside `tmp_dir` with safer handling of compressed/uncompressed outputs.
- `sqanti-sim.transcripts.fa` is consistently written under `--dir`.

### Documentation
- Added guidance for parallel runs, including pre-creating `.fai` indexes and job-specific temp dirs.

## SQANTI-SIM 0.3.0 (25/07/2025)

### Added

- Include new R code in the evaluation module to use `quant.file` and compute key quantification performance metrics: Spearman Correlation Coefficient (SCC), Median Relative Difference (MRD), Normalized Root Mean Square Error (NRMSE), and Percentage of Expressed Transcripts (PET).
- Add conditional plot generation for true vs. estimated TPM, violin plot of relative differences, and an additional scatter plot.
- Added compatibility with PBSIM3 v3.0.5+, supporting BAM output from PBSIM3 simulations ([#12](https://github.com/ConesaLab/SQANTI-SIM/issues/12)).
- Added symbolic link for `SQANTI3/cupcake`.

### Changed

- This commit updates the SQANTI3 version (now v5.2) used in the SQANTI-SIM pipeline to ensure compatibility and avoid the necessity of installing the Cupcake package. This change simplifies the setup process and reduces potential conflicts with other dependencies.
- Enhanced PBSIM3 simulation with robust handling of compressed/uncompressed output files.
- Standardized relative imports across cupcake modules for better package organization
- Better separation of concerns in report generation.

### Fixed

- Fixed NanoSim single-threaded execution to avoid multiprocessing issues
- Updated `ggplot2` syntax from deprecated `..count..` to `after_stat(count)` to avoid warnings.
- Fixed data filtering to include zero values (`>= 0` instead of `> 0`).
- Added safety checks for radar charts to prevent errors when no data is available.
- Improved file existence checks and error messages.
- Added `nanosim` and `pbsim3` to Conda environment dependencies.
- Fixed threading issues and import cleanup.

## SQANTI-SIM 0.2.2 (11/02/2024)

### Fixes:

- Addressed issues with SQANTI-SIM evaluation metrics resulting from redundant TP isoforms.

## SQANTI-SIM 0.2.1 (04/10/2023)

### Changes:

- Fixed SQANTI-SIM report for CAGE and short-read coverage when not provided.
- Improved PBSIM3 simulation output file naming consistency.
- Resolved CAGE simulation issue when `--dir` parameter is missing.
- Updated SQANTI-SIM toy example dataset.

## SQANTI-SIM 0.2.0 (22/08/2023)

### :rocket: New Features and Major Changes

- Implemented the simulation of **CAGE-seq** orthogonal data (`--CAGE`) when running SQANTI-SIM in *sample* mode.
- Added PacBio long read simulation using **PBSIM3** (`--pbsim`).
- Added the `full-sim` mode, which executes the *classif*, *design* and *sim* modules, allowing users to run the complete simulation with just **one simple instruction**.
- Provided pre-trained models and characterized datasets of the WTC11 human cell line.
- Updated pre-trained NanoSim models with WTC11 human cell line dRNA and cDNA data. Additionally, users have the option to utilize their specific pre-trained NanoSim models using the `--nanosim_model` parameter.
- Enhanced the `--diff_exp` parameter by deprecating `--low_prob` and `--high_prob`. Now, `--diff_exp` is a numeric value that allows users to adjust with a single parameter the bias of known and novel expression levels.
- Updated SQANTI-SIM evaluation report style.

### :bug: Bug Fixes and Minor Changes

- Added the option `--expr_file` to provide an expression distribution file to `sqanti-sim.py design sample`  to avoid mapping the same reads in different executions.
- When using the `--long_reads` option in `sqanti-sim.py design sample` mode, SQANTI-SIM now generates an expression file named "sqanti-sim_expression.tsv." This file can be reused in future executions using `--expr_file`.
- Added a default number of novel transcripts to simulate when the user does not specify any.
- Added additional example files, providing users with practical examples.
- Updated the classification algorithm to the latest SQANTI3 release, version 5.1.2, ensuring up-to-date transcript classification results.
- Updated the `sqanti-sim.py design sample` random expression sampling by implementing inverse transform sampling from ECDFs.
- Fixed Partial True Positives (PTP) and Positive Detection Rate (PDR) metrics to consider only non-redundant transcript models.
- Fixed conda environment installation issues related to bcbio-gff and updated dependencies.
- Fixed SQANTI-SIM Report generating empty tables when not all structural categories were detected. 

***

## SQANTI-SIM 0.1.0 (14/07/2022)

- :tada: Initial release!