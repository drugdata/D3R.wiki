This is the commandline that will be passed to the **blastnfilter** script by **celpprunner.py**.  The following will be set with the following values:

#### --nonpolymertsv \<value\>
The **\<value\>** will be set to the full path to the **new_release_structure_nonpolymer.tsv** file

#### --sequencetsv \<value\>
The **\<value\>** will be set to the full path to the **new_release_structure_sequence.tsv** file

#### --outdir \<value\>
The **\<value\>** will be a full directory path where output from **blastnfilter** should be written

### Example
```Bash
<script> --nonpolymertsv /data/2015/dataset.week.1/stage.1.dataimport/new_release_structure_nonpolymer.tsv \ 
--sequencetsv /data/2015/dataset.week.1/stage.1.dataimport/new_release_structure_sequence.tsv \
--outdir /data/2015/dataset.week.1/stage.2.blastnfilter
```