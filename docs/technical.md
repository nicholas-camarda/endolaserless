# Technical notes

Folders, input files and script outputs for the analysis. The [README](../README.md) covers installing and running it.

- [Path settings](#path-settings)
- [Input files](#input-files)
- [NPI analysis](#npi-analysis)
- [Neovascularization scripts](#neovascularization-scripts)
- [Where files belong](#where-files-belong)
- [Checks](#checks)

## Path settings

`scripts/project_paths.R` resolves every path from three roots. Each is read from an environment variable; when the variable is unset, the script uses the default written in that file, which matches the maintainer's machine.

| Variable | Holds | Used for |
| --- | --- | --- |
| `ENDOLASERLESS_CODE_ROOT` | This repository | Reported in audit output |
| `ENDOLASERLESS_RUNTIME_ROOT` | Regenerated workbooks, logs and scratch outputs | `processed_data/` and `output/` |
| `ENDOLASERLESS_CLOUD_ROOT` | The study folder | Raw inputs in `data/raw/`; published outputs in `outputs/` |

Analysis runs write only under the runtime root. The study folder's `outputs/` directory receives files only through an explicit, reviewed publish step.

## Input files

The scripts read these files from `data/raw/` under the study folder:

| File | Read by |
| --- | --- |
| `Stats Wisconsin (Nick Edited).xlsx` (sheet 6) | `scripts/endolaserless_analysis-2.R` |
| `prn_injections.xlsx` (sheet 1) | `scripts/count_prn_injections.R` |
| `2024-10-22 Endolaserless_RedCap_Data.xlsx` | `scripts/count_prn_injections.R` |

## NPI analysis

Entry points: `scripts/endolaserless_analysis-2.R` and `scripts/count_prn_injections.R`.

Folders under the runtime root:

| Folder | Contents |
| --- | --- |
| `processed_data/npi_project/output-week4_week16_baseline/` | Processed NPI tables written by `endolaserless_analysis-2.R`, including `cached_long_input_data.xlsx`, which `count_prn_injections.R` reads |
| `output/npi_project/output-week4_week16_baseline/` | Analysis outputs |
| `output/npi_project/count_prn_injections/` | PRN injection exports |
| `output/npi_project/latest_data_intake_audit/` | Read-only intake report and inventory CSVs from `scripts/latest_data_intake_audit.R` |
| `processed_data/npi_project/archive/` | Earlier processed tables that used a week 4 baseline only; no analysis script reads them |

## Neovascularization scripts

`scripts/neovascularization_project.R` creates `processed_data/neovascularization_project/` and `output/neovascularization_project/` under the runtime root and previews which files a publish step would copy. It copies nothing unless called with `dry_run = FALSE`, and it skips logs, caches, temporary files and `.DS_Store`.

`scripts/neovascularization_data_audit.R` inventories the neovascularization inputs. It is not part of the NPI analysis.

## Where files belong

- Analysis code stays in this repository.
- Regenerated workbooks, logs, caches and scratch outputs stay under the runtime root.
- Selected outputs are copied from the runtime root to the study folder's `outputs/` directory only through an explicit, reviewed step.
- The PNG files in `docs/` are display copies for the README. They are not the files the figures are generated from.

## Checks

- `Rscript tests/run_tests.R` checks path resolution and that no script writes into the repository or the study folder. It opens no study data.
- After changing a script, check its own outputs and the outputs of any script that reads them. `count_prn_injections.R` depends on `endolaserless_analysis-2.R`.
