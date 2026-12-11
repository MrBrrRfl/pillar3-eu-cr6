# EU CR6 - Italian IRB banks, dataset version 1.0

Template EU CR6 (IRB approach - credit risk exposures by exposure class and PD range) of the Pillar 3
disclosures of Italian banks using internal ratings, Corporate and Retail exposure classes.
One row per bank, reference date, exposure class, approach and PD band (the seven PD bands and the
default row; no sub-bands, subtotals or totals, so summing a column does not count an exposure twice).

Values are as published by the banks. The only change is a unit conversion (CCF in percentage points
converted to decimals), flagged row by row in `corrected_field` and `declared_value`.
Empty cells were not published. Not affiliated with any bank or with the EBA.

## Files

| File | Rows | Banks |
|---|---|---|
| `eu-cr6-italian-irb-all-dates.csv` | 1128 | 10 |
| `eu-cr6-italian-irb-2025-06-30.csv` | 380 | 8 |
| `eu-cr6-italian-irb-2025-12-31.csv` | 419 | 9 |
| `eu-cr6-italian-irb-2026-06-30.csv` | 329 | 7 |
| `eu-cr6-italian-irb-all-dates.parquet` | 1128 | 10 |
| `sources.csv` | 25 | 10 |

The Parquet file has the same rows and columns as the all-dates CSV, typed (amounts as DECIMAL(18,6)).
`sources.csv` lists, for each bank, date and source, the XBRL submission to the EBA Pillar 3 Data Hub
or the Pillar 3 report in PDF (with the pages read) used for the rows, with its address, submission and
download dates, SHA-256 and number of rows.
`SHA256SUMS` lists the SHA-256 of every file.

CSV: UTF-8 with ASCII content only, comma separator, CRLF line endings, header in the first row.
Numbers use a decimal point, no thousands separator, no exponent. Amounts in EUR million are exact
to the euro (up to 6 decimals). Ratios are decimals, rounded to 10 decimals.

## Columns

The same columns in every file, one row per bank, date, exposure class, approach and PD band.

| Column | Description |
|---|---|
| `bank_id` | Short bank identifier used across the dataset. |
| `bank_name` | Bank name as shown on the site. |
| `reference_date` | Reference date of the disclosure, YYYY-MM-DD. |
| `exposure_class` | EU CR6 exposure class, without the approach. |
| `approach` | A-IRB or F-IRB. |
| `pd_band` | PD band of the EU CR6 row, in percent; "100.00 (Default)" is the defaulted row. |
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
| `source` | Where the row comes from: "EBA Pillar 3 Data Hub, XBRL" or "Pillar 3 report (PDF), p. N". |
| `dataset_version` | Version of this dataset. |

## Banks

| bank_id | Bank | Prudential entity | LEI | Dates |
|---|---|---|---|---|
| ISP | Intesa Sanpaolo | Intesa Sanpaolo S.p.A. | 2W8N8UU78PMDQKZENC08 | 2025-06-30, 2025-12-31, 2026-06-30 |
| UCG | UniCredit | UNICREDIT, SOCIETA' PER AZIONI | 549300TRUWO2CD2G5692 | 2025-06-30, 2025-12-31, 2026-06-30 |
| BBPM | Banco BPM | BANCO BPM SOCIETA' PER AZIONI | 815600E4E6DCD2D25E30 | 2025-06-30, 2025-12-31, 2026-06-30 |
| BPER | BPER Banca | BPER Banca S.p.A. | N747OI7JINV7RUUH6190 | 2025-06-30, 2025-12-31, 2026-06-30 |
| CREDEM | Credem | CREDITO EMILIANO HOLDING S.p.A. | 815600AD83B2B6317788 | 2025-06-30, 2025-12-31, 2026-06-30 |
| MB | Mediobanca | MEDIOBANCA - BANCA DI CREDITO FINANZIARIO S.p.A. | PSNL19R2RXX5U3QWHI44 | 2025-06-30, 2025-12-31, 2026-06-30 |
| MPS | Monte dei Paschi di Siena | Banca Monte dei Paschi di Siena S.p.A. | J4CP7MHCXR8DAQMKIL78 | 2025-06-30, 2025-12-31, 2026-06-30 |
| SELLA | Banca Sella | MAURIZIO SELLA S.A.p.A. | 815600F24AE25C9D1B94 | 2025-12-31 |
| DESIO | Banco Desio | BRIANZA UNIONE DI LUIGI GAVAZZI E STEFANO LADO S.A.p.A. | 815600A069BDDE109726 | 2025-12-31 |
| POPSO | Banca Popolare di Sondrio | BANCA POPOLARE DI SONDRIO S.p.A. | J48C8PCSJVUBR8KCW529 | 2025-06-30 |

## Licence

The dataset is published under the Creative Commons Attribution 4.0 International licence (CC BY 4.0): it can be reused, also commercially, provided the source is cited. The underlying figures are public Pillar 3 disclosures of the banks, collected from the EBA Pillar 3 Data Hub and the banks' Pillar 3 reports.

## How to cite

pillar3 (2026). EU CR6 benchmark of Italian IRB banks, dataset version 1.0. https://pillar3.app. Licence CC BY 4.0.
