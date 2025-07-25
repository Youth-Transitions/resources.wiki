We calculate a set of measures for individuals from age 16 that summarise their education and labour market participation.

In the [fft.metrics.sql](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.metrics.sql) script, we calculate both annual and monthly metrics, output into tables *fft.metrics* and *fft.metrics_monthly* respectively. Annual metrics are calculated on the basis of both academic and tax years.

To complete this process successfully, the source data relating to those metrics of interest must have been processed first. Any data not in the form created by the related example script will not be included in the metrics (but the non-existence of a source will not cause the fft.metrics.sql script to fail). Metrics maximally depends on:

- [School Census](https://github.com/Youth-Transitions/resources/wiki/School-Census)
  - create the [fft.census_details](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.census_details.sql) table
    - post-load processing, to calculate best guess entry and leaving dates in the [fft.census_dates](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.census_dates.sql) table
- [ILR](https://github.com/Youth-Transitions/resources/wiki/ILR)
  - the [fft.ilr_aims](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.ilr_aims.sql) table
- [HESA](https://github.com/Youth-Transitions/resources/wiki/HESA)
  - the [fft.hesa](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.hesa.sql) table
- [Employment](https://github.com/Youth-Transitions/resources/wiki/Employment)
  - the [fft.employment](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.employment.sql) table
  - the [fft.earnings](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.earnings.sql) table
- [Benefits](https://github.com/Youth-Transitions/resources/wiki/Benefits)
  - the [fft.benefits](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.benefits.sql) table

