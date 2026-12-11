# Endolaserless

R code for the retinal nonperfusion analysis of the Laserless Study ([NCT02976012](https://clinicaltrials.gov/study/NCT02976012)), a randomized trial of vitrectomy without endolaser for vitreous hemorrhage from proliferative diabetic retinopathy. After preoperative and intraoperative aflibercept, eyes were randomized to 4 monthly injections then every 8 weeks (q8) or 2 monthly injections then every 16 weeks (q16). The registered trial followed eyes for 52 weeks; these scripts use extended follow-up to measure how the nonperfusion index (NPI) changed over three years and how that change related to dosing schedule and to as-needed (PRN) injections.

<img src="docs/Figure1.png" width="480" alt="NPI for each eye at weeks 4, 52, 104 and 152, with q8 eyes as squares and q16 eyes as circles">

*Manuscript Figure 1: NPI at weeks 4, 52, 104 and 152 by dosing schedule. [Figure 2](docs/Figure2.png), [Figure 3](docs/Figure3.png) and [Supplementary Figure 1](docs/SupplementalFigure1.png) are in `docs/`.*

## Research questions

1. Did NPI change between week 4 and weeks 52, 104 and 152?
2. Did the change in NPI differ between the q8 and q16 schedules?
3. Did the number of PRN injections differ between the schedules?
4. Within each schedule, was the cumulative number of injections associated with NPI?

## Data access

The analysis reads participant-level trial data from three Excel workbooks: the NPI and scheduled-injection workbook, the PRN injection workbook and a REDCap export. They are not in this repository. Contact the maintainer about access. The tests run without them.

## Requirements

- R 4.4 (last run with 4.4.2)
- CRAN packages tidyverse, readxl, openxlsx, ggprism, lmerTest, broom.mixed, rstatix, skimr, GetoptLong and digest. Their versions are not pinned.
- The three study workbooks, to run the analysis

## Install and first run

```sh
git clone https://github.com/nicholas-camarda/endolaserless.git
cd endolaserless
Rscript -e 'install.packages(c("tidyverse", "readxl", "openxlsx", "ggprism", "lmerTest", "broom.mixed", "rstatix", "skimr", "GetoptLong", "digest"), repos = "https://cloud.r-project.org")'
Rscript tests/run_tests.R
```

The tests take a few seconds and end with `PASS all R tests`.

## Run the analysis

Set two absolute paths. The workbooks go in `data/raw/` under the first; every output is written under the second.

```sh
export ENDOLASERLESS_CLOUD_ROOT=/path/to/study-folder
export ENDOLASERLESS_RUNTIME_ROOT=/path/to/output-folder
```

Run the scripts from the repository root, in this order:

```sh
Rscript scripts/latest_data_intake_audit.R
Rscript scripts/endolaserless_analysis-2.R
Rscript scripts/count_prn_injections.R
```

| Script | What it does |
| --- | --- |
| `latest_data_intake_audit.R` | Lists the input files it found and which ones the analysis will read. Changes no data. |
| `endolaserless_analysis-2.R` | Cleans the NPI and injection data and fits the NPI models. |
| `count_prn_injections.R` | Summarizes PRN injections. Reads a table the previous script writes. |

The three together take about a minute on a laptop. Each exits with status 0 and prints nothing when it succeeds.

## Outputs

| Folder under the output path | Contents |
| --- | --- |
| `output/npi_project/latest_data_intake_audit/` | `latest_data_intake_audit.md`, the file to open first, and its inventory tables |
| `output/npi_project/output-week4_week16_baseline/` | Model and comparison workbooks, by follow-up window and by all-data or complete-case set |
| `output/npi_project/count_prn_injections/` | PRN injection tables and `prn_plots.pdf` |
| `processed_data/npi_project/` | Cleaned tables the models read, and `output_log.txt` |

[Technical notes](docs/technical.md) list the expected input file names and every folder.

## Limits

- The figures in `docs/` are copies of the manuscript figures. The scripts write the tables behind them.
- `scripts/neovascularization_project.R` and `scripts/neovascularization_data_audit.R` set up folders and inventory data for an analysis of neovascularization outcomes. Its endpoints are not defined and it produces no results.
- Without the two environment variables the scripts use the maintainer's folder layout ([path settings](docs/technical.md#path-settings)).

## Development

`Rscript tests/run_tests.R` checks path resolution and that no script writes into the repository or the study-data folder. It opens no study data.

## License and contact

Released under the [MIT License](LICENSE), which covers the code only. Maintained by Nick Camarda ([@nicholas-camarda](https://github.com/nicholas-camarda)).
