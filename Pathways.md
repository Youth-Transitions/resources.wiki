In [Post-16 pathways to employment for lower attaining pupils](https://www.nuffieldfoundation.org/wp-content/uploads/2021/09/Post-16-pathways-to-employment-for-lower-attaining-pupils-are-they-working.pdf) we studied the pathways through post-16 study taken by young people who had low levels of achievement by the end of Key Stage 4 (roughly, age 16).

This included, inter alia, defining "learning pathways" for young people enrolled in further education establishments (for example, colleges). These are broad "programmes of study" derived from the learning aims (qualifications) they were observed to be studying.

The [fft.pathways.sql](https://github.com/Youth-Transitions/resources/blob/tree/main/scripts/fft.pathways.sql) script derived a number of variables, including *type\_id*, which is the learning pathway that we used. The values it produces are (in decreasing priority):
<TABLE>
<TR><TD>1</TD><TD>Level 4 or above</TD></TR>
<TR><TD>11</TD><TD>Advanced (Level 3) apprenticeship</TD></TR>
<TR><TD>12</TD><TD>2 or more A-levels or AS-levels</TD></TR>
<TR><TD>13</TD><TD>Advanced 14-19 Diploma</TD></TR>
<TR><TD>14</TD><TD>Large Level 3 BTEC/OCR National or T-levels</TD></TR>
<TR><TD>15</TD><TD>Level 3 NVQ (National Vocational Qualification)</TD></TR>
<TR><TD>16</TD><TD>Mixed Level 3 (studying an A- or AS-level alongside another Level 3 qualification type, with total size at least Level 3 minimum ("full width"), but without sufficient in any one type)</TD></TR>
<TR><TD>17</TD><TD>Other "full" Level 3 (any other Level 3 qualifications, equivalent to 2 or more A-levels)</TD></TR>
<TR><TD>20</TD><TD>Mixed Level 2/3 (includes some Level 3, "full" width if Level 2 are also included)</TD></TR>
<TR><TD>21</TD><TD>Partial Level 2/3 (studying qualifications at both Level 2 and 3, but taken together are not "full" width)</TD></TR>
<TR><TD>22</TD><TD>Partial Level 3 (studying at Level 3, but less than 2 A-level equivalent)</TD></TR>
<TR><TD>31</TD><TD>Level 2 Apprenticeship</TD></TR>
<TR><TD>32</TD><TD>Traineeship</TD></TR>
<TR><TD>33</TD><TD>Standard (Level 2) 14-19 Diploma</TD></TR>
<TR><TD>34</TD><TD>Level 2 NVQ</TD></TR>
<TR><TD>35</TD><TD>Other "full" Level 2 (i.e. qualifications equivalent to 5 or more GCSE grades A*-C or 9-4)</TD></TR>
<TR><TD>41</TD><TD>Partial Level 2</TD></TR>
<TR><TD>42</TD><TD>Below Level 2</TD></TR>
</TABLE>

The code calculates pathways on three enumeration dates each year. These dates are set in a table variable @dates. We have chosen the third Thursday on each of each of October, January and May (i.e. once per term in each academic year).

By default, the script is set with *@reentrant\_mode* enabled. This means that if the script is interrupted before it finishes (e.g. if SRS goes down), it will pick up where it left off when restarted. Setting *@reentrant\_mode* to 0 would clear out any records from a previous run and start again.

The other columns calculated in fft.pathways are:

- **upin\_anon**, the pseudonymised establishment, based on UPIN
- **ukprn\_anon**, the pseudonymised establishment, based on UKPRN
- **ssa_tier2**, a classification (SSA Tier 2) for the subject of the dominant qualification in the programme of study
- **is\_composite**, whether the pathway is made of multiple qualifications, for example multiple A-level qualifications
- **is\_framework**, whether the dominant qualification is a framework apprenticeship
- **is\_standard**, whether the dominant qualification is a standard apprenticeship
- **has\_sfl\_english**, whether the student is studying Skills for Life (SFL) English alongside or as part of the main pathway
- **has\_sfl\_maths**, whether the student is studying Skills for Life (SFL) mathematics alongside or as part of the main pathway
- **level**, the level of the pathway
- **is\_completed**, whether the student completed any of the qualifications in this pathway
- **is\_achieved**, whether the student achieved (passed) any of the qualifications in this pathway
- **length\_of\_study**, the length (in days) of the dominant qualification within the pathway





