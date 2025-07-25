## Background

**Post-16 Learning Aims** (PLAMS) is a collection of learning aims studied by post-16 (post-compulsory) students in schools.

It was designed to be analogous to the [ILR Aims](https://github.com/Youth-Transitions/resources/wiki/ILR) dataset, although limited to the subset of variables related to which qualifications were being studied and when.

Data on learning aims being studied is collected each year as part of October [School Census](https://github.com/Youth-Transitions/resources/wiki/School-Census).

Learning aims are matched to subsequent results collected from awarding bodies. Grades will be present where a learning aim has been matched to a result.

In some cases, learning aim records are added to PLAMS on the basis of data collected from awarding bodies rather than School Census, where the aim was not included in a schools' census submission.

## Processing
The processing we carry out in [fft.plams.sql](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.plams.sql) is designed to determine which qualifications students in schools were studying post-16 and when. 

In particular we are interested in the Qualification Accreditation Number (QAN) along with start and end dates. These are equivalent to aim_id, start_date and end_date in [fft.aims.sql](https://github.com/Youth-Transitions/resources/blob/main/scripts/fft.aims.sql) which covers qualifications taken by students in further education providers.

In some cases, the source column pl_qan is null in the source PLAMS data provided in the NPD_i2 database. These relate to records that were injected from Key Stage 5 exam data. This occurs when, for example, a qualification aim is not provided for a student during the School Census data collection process but is instead created from an exam entry record. In these cases the qan is sourced from pl_qan_att (or pl_qan_aat) columns.