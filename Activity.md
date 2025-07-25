The [fft.activity.sql](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.activity.sql) script calculates monthly indicators of the activities undertaken by young people at age 16 and 17, the two years following completion of compulsory schooling.

These activities include:

- Days enrolled at school (based on School Census)
- Days enrolled in further education (based on ILR)
- Days enrolled in higher education (based on HESA)
- Days in employment (based on employment data)
- Days on out-of-work benefits (based on benefits data)
- Days in receipt of other (not out-of-work) benefits
- Days in education (based on NCCIS)
- Days in training, including apprenticeships (based on NCCIS)
- Days in employment (based on NCCIS)
- Days in self-employment (based on NCCIS)
- Days in custody (based on NCCIS)
- Days not in education employment and training (NEET) but active in the labour market (based on NCCIS)
- Days not in education employment and training (NEET) and inactive in the labour market (based on NCCIS)

To complete this process successfully, the source data relating to those activities of interest must have been processed first. Any data not in the form created by the related example script will not be included in the activities (but the non-existence of a source will not cause the fft.activity.sql script to fail). Activity maximally depends on:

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
- [Nccis Spells](https://github.com/Youth-Transitions/resources/wiki/nccis_spells)
  - the [fft.nccis_spells](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.nccis_spells.sql) table

