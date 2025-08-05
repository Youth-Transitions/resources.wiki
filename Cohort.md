The Cohort table includes the identifiers of the individuals for which you wish to calculate [Metrics](https://github.com/Youth-Transitions/resources/wiki/Metrics), together with their birth cohort (the academic year in which they were born). The metrics are calculated with reference to the year in which individuals turn 17 (the first year of post-16 study for most young people in England).

The example script we have provided is based on individuals found in School Census. However, there are other approaches to defining the study cohort. In other projects we have used end of Key Stage 4 data from National Pupil Database, for example.

## Processing

The example script depends on having run:

- [School Census](https://github.com/Youth-Transitions/resources/wiki/School-Census)
  - create the [fft.census_details](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.census_details.sql) table
    - post-load processing, to calculate best guess entry and leaving dates in the [fft.census_dates](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.census_dates.sql) table