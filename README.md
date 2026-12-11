# pillar3 – EU CR6 benchmark of Italian IRB banks

Data and method behind https://pillar3.app: the EU CR6 table of the Pillar 3 disclosures (IRB approach, credit risk exposures by exposure class and PD range) of the Italian banks using internal ratings, Corporate and Retail exposure classes.

Independent work. Not affiliated with the EBA, the ECB or any bank. Not advice.

## Contents

- [`data/v1.0/`](data/v1.0/) – The dataset, version 1.0: one CSV per date and one with all dates, the same rows in Parquet, the sources of each bank and date (sources.csv) and the SHA-256 of every file (SHA256SUMS). Its README describes files and columns.
- [`data/v1.0/eu-cr6-italian-irb-all-dates.xlsx`](data/v1.0/eu-cr6-italian-irb-all-dates.xlsx) – The all-dates CSV as an Excel file, the one downloaded from the site. A convenience copy: it is not listed in SHA256SUMS, which covers the release files.
- [`METHODOLOGY.md`](METHODOLOGY.md) – How the data are collected, checked and aggregated on the site. Generated from the texts of the site.

## Licence

The dataset is published under the Creative Commons Attribution 4.0 International licence (CC BY 4.0): it can be reused, also commercially, provided the source is cited. The underlying figures are public Pillar 3 disclosures of the banks, collected from the EBA Pillar 3 Data Hub and the banks’ Pillar 3 reports.

## How to cite

pillar3 (2026). EU CR6 benchmark of Italian IRB banks, dataset version 1.0. https://pillar3.app. Licence CC BY 4.0.

## Contact

Questions and corrections: <https://pillar3.app/contact/>.
