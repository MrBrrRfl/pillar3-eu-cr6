# Methodology

EU CR6 benchmark of Italian IRB banks, dataset version 1.0. The texts are those of the About and Notes & sources pages of https://pillar3.app: this file is generated from them, not written by hand.

## About

pillar3.app tackles a practical problem. Italian banks publish their IRB exposures in the Pillar 3 EU CR6 table, each in its own format and with its own labels, so a proper comparison takes days of manual work. This site does that work once, traces every figure back to its source and makes the result free to explore and to download.

### How it is built

I built it with a team of AI agents. They collected the published data and wrote the pipeline. I decided what they should do and checked every result.

### What it is not

It’s a personal project. Not affiliated with any bank or with the EBA. Not investment or regulatory advice. Figures are taken from public Pillar 3 disclosures and may be revised; corrections are listed in [Notes & sources](https://pillar3.app/notes/#n-version).

## Labels and EBA classes

Labels that combine several EBA exposure classes, and the classes they contain. Single classes keep their EBA name.

- **Corporates (total IRB)**: Corporates – Other (A-IRB); Corporates – Specialised lending (A-IRB); Corporates – Purchased receivables (A-IRB); Corporates – Other (F-IRB); Corporates – Specialised lending (F-IRB); Corporates – Purchased receivables (F-IRB)
- **Corporates (A-IRB)**: Corporates – Other (A-IRB); Corporates – Specialised lending (A-IRB); Corporates – Purchased receivables (A-IRB)
- **Corporates (F-IRB)**: Corporates – Other (F-IRB); Corporates – Specialised lending (F-IRB); Corporates – Purchased receivables (F-IRB)
- **Specialised lending (A-IRB + F-IRB)**: Corporates – Specialised lending (A-IRB); Corporates – Specialised lending (F-IRB)
- **Retail (total)**: Retail – Secured by residential real estate; Retail – Qualifying revolving (QRRE); Retail – Other; Retail – Purchased receivables
- **Retail – Other incl. purchased receivables**: Retail – Other; Retail – Purchased receivables

## Reading the pool

The pool, Italian IRB banks, is the exposure-weighted average of its banks (EAD for PD, LGD, density and EL / EAD; off-balance-sheet exposure for the CCF); for EAD it is the sum. “n = 5 of 6” means that one bank of the pool has no value for that selection.

## How figures are computed

Every value is an exposure-weighted average built from the rows of the bank’s EU CR6: PD, LGD, density and EL / EAD are weighted by EAD, CCF by off-balance-sheet exposure before conversion. An empty cell is left out of the PD and LGD averages and counts as zero in RWEA, expected loss and CCF.

## How the data are checked

Figures come from each bank’s XBRL submission to the EBA Pillar 3 Data Hub, or from its Pillar 3 report in PDF where there is no submission. Every row is checked against the PDF report of the same date, and totals are recomputed from the PD bands. Values published in a different unit are converted, with the original kept in the CSV; nothing else is changed or estimated. Figures a bank did not disclose, or that are inconsistent, are not shown and are explained in a note.

## Banks and perimeter

- **BPER Banca**: From 12/2025 includes the Banca Popolare di Sondrio group.
- **Monte dei Paschi di Siena**: From 12/2025 includes the Mediobanca group (consolidated since 30/09/2025). From March 2026 other corporates, SMEs included, move from A-IRB to F-IRB. Corporate figures at June 2026 are not comparable with earlier dates.
- **Mediobanca**: From 12/2025 its exposures are already inside the figures of Monte dei Paschi di Siena, so it is not shown on Benchmark and is not in the pool, to avoid counting them twice. Its own figures stay in Bank profile and in the CSV.
- **Banca Popolare di Sondrio**: Last data 06/2025; then part of BPER Banca.

## Rounding

Each bank rounds its figures in its own way: amounts in thousands or in millions of euros, percentages with two or four decimals. The CSV keeps every figure as the bank published it. Values on screen are computed from those figures, as averages over PD bands, classes and banks, and shown with fixed decimals. The table below shows, for each bank and date, the unit of amounts and the decimals of percentages.

Weights in pool are computed by us.

Each cell: unit of amounts · decimals of percentages.

| Bank | June 2025 | December 2025 | June 2026 |
| --- | --- | --- | --- |
| Intesa Sanpaolo | EUR m · 2 | EUR m · 2 | EUR m · 2 |
| UniCredit | EUR m · 2 | EUR m · 2 | EUR m · 2 |
| Banco BPM | EUR m · 2 | EUR m · 2 | EUR m · 2 |
| BPER Banca | EUR m · 2 (XBRL+PDF) | EUR m · 2 | EUR m · 2 |
| Credem | EUR k · 2 | EUR k · 2 | EUR k · 2 |
| Mediobanca | EUR k · 4 | EUR k · 4 (PDF) | EUR k · 4 (PDF) |
| Monte dei Paschi di Siena | EUR k · 4 | EUR k · 4 | EUR k · 4 |
| Banca Sella | – | EUR m · 2 | – |
| Banco Desio | – | EUR m · 2 | – |
| Banca Popolare di Sondrio | EUR k · 4 | – | – |

2 decimals: a value such as 1.23%. A dash: no EU CR6 for the bank at that date. PDF: read from the bank’s Pillar 3 report, as there is no XBRL submission (Mediobanca from December 2025). XBRL+PDF: BPER Banca at June 2025, two retail classes from the report, same rounding.

## Columns of the CSV

The same columns in every file, one row per bank, date, exposure class, approach and PD band.

| Column | Description |
| --- | --- |
| `bank_id` | Short bank identifier used across the dataset. |
| `bank_name` | Bank name as shown on the site. |
| `reference_date` | Reference date of the disclosure, YYYY-MM-DD. |
| `exposure_class` | EU CR6 exposure class, without the approach. |
| `approach` | A-IRB or F-IRB. |
| `pd_band` | PD band of the EU CR6 row, in percent; “100.00 (Default)” is the defaulted row. |
| `ead_eur_m` | Exposure at default (post CRM and post CCF), EUR million. |
| `pd` | Exposure-weighted average PD, as a decimal (0.0123 = 1.23%). |
| `lgd` | Exposure-weighted average LGD, as a decimal. |
| `rwea_eur_m` | Risk-weighted exposure amount after supporting factors, EUR million. |
| `el_eur_m` | Expected loss amount, EUR million. |
| `ccf` | Exposure-weighted average CCF, as a decimal. |
| `offbs_pre_ccf_eur_m` | Off-balance-sheet exposures before conversion factors, EUR million (the weight of the CCF average). |
| `maturity_years` | Exposure-weighted average maturity, in years. |
| `corrected_field` | Column converted to the unit of this dataset. Empty where not converted. |
| `declared_value` | Value as published by the bank, in its own unit. |
| `source` | Where the row comes from: “EBA Pillar 3 Data Hub, XBRL” or “Pillar 3 report (PDF), p. N”. |
| `dataset_version` | Version of this dataset. |

## Version and corrections

| Version | Date | Change |
| --- | --- | --- |
| 1.0 | At release | First release. |

## Licence

The dataset is published under the Creative Commons Attribution 4.0 International licence (CC BY 4.0): it can be reused, also commercially, provided the source is cited. The underlying figures are public Pillar 3 disclosures of the banks, collected from the EBA Pillar 3 Data Hub and the banks’ Pillar 3 reports.

## How to cite

pillar3 (2026). EU CR6 benchmark of Italian IRB banks, dataset version 1.0. https://pillar3.app. Licence CC BY 4.0.

## Sources

EBA Pillar 3 Data Hub, XBRL-CSV submissions of each bank (table EU CR6). Where a bank has no XBRL submission for a date or a class, its Pillar 3 report in PDF. The submission or report used for each bank and date, with its date, is listed in [sources.csv](data/v1.0/sources.csv).
