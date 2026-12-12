
R code and data for the decomposition of within-function changes in payer shares, using the System of Health Accounts (SHA 2011) tables of Eurostat for 25 European countries, 2015-2024.

## Contents

| Folder / file | Content |
|---|---|
| `analysis_step01-14.R` | Full analysis (one script, steps 01-14) |
| `data/` | Eurostat tables as downloaded in December 2026: `hlth_sha11_hchf.csv` (function x financing scheme) and `hlth_sha11_hf.csv` (financing scheme) |
| `figures/` | Figures of the article (PNG, PDF) |

## How to run

1. Set `proj` at the top of the script to the folder that contains `data/`.
2. Run the whole script. Excel outputs are written to `output/`, figures to `figures/`.

If the files in `data/` are missing, the script downloads the tables from Eurostat. Later Eurostat revisions may then change results slightly.

Software: R 4.5.2 with data.table 1.18.6.1, openxlsx 4.2.9, ggplot2 4.0.3 and eurostat 4.1.1. Simulations and random permutations use 999 replications with seed 20261206.

## Code flow

| Step | What it does | Output |
|---|---|---|
| 01 | Setup, data, coverage audit | Fig. OR1.1, Online Resource 1 |
| 02 | Balanced panel, decomposition functions | - |
| 03 | Measures of change, noise level | - |
| 04 | Main decomposition, alternative designs | Table 2, Fig. 1, Online Resources 2-3 |
| 05 | COVID-19 scenarios | Online Resource 4 |
| 06 | Total CHE, noise factors, voluntary schemes | Fig. 2, Online Resources 3, 4, 6, 7 |
| 07 | Break-adjusted design, averaging | Online Resources 2, 7, 8 |
| 08 | Classification rule, permutations, further checks | Table 2, Online Resources 2, 4-11 |
| 09 | Block permutation reference | Online Resource 7 |
| 10 | Soft break adjustment, 2021 break | Online Resource 9 |
| 11 | Leave-one-year-out, function contributions | Online Resources 7, 8, 11 |
| 12 | Noise calibration, independent noise | Online Resource 7 |
| 13 | Noise calibration, dependent noise | Online Resource 7 |
| 14 | Persistence estimated from the data | Online Resource 7 |

## Data source

Eurostat, Health care expenditure by function and financing scheme (hlth_sha11_hchf) and by financing scheme (hlth_sha11_hf). https://ec.europa.eu/eurostat/data/database
