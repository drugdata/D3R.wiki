This is the commandline that will be passed to the **blastnfilter** script by [celpprunner.py](celpprunner.py).  The following will be set with the following values:

#### --nonpolymertsv \<value\>
The **\<value\>** will be set to the full path to the **new_release_structure_nonpolymer.tsv** file

#### --sequencetsv \<value\>
The **\<value\>** will be set to the full path to the **new_release_structure_sequence.tsv** file

#### --pdbblastdb \<value\>
The **\<value\>** will be set to output directory of pdb blast database (/data/blast-output/current on nif1
which contains pdb_db.phr, pdb_db.pin, pdb_db.psq, pdb_seqres.txt files)

#### --compinchi \<value\>
The **\<value\>** will be set to the **Compinchi-inch.ich** file that is downloaded into **stage.2.dataimport** by [celpprunner.py](celpprunner.py) **import** task

#### --crstyalph \<value\>
The **\<value\>** will be set to the **new_release_crystallization_pH.tsv** file which is downloaded into **stage.2.dataimport** by cron script.

#### --outdir \<value\>
The **\<value\>** will be a full directory path where output from **blastnfilter** should be written

### Example
```Bash
blastnfilter.py \
--nonpolymertsv /data/celpp/2015/dataset.week.1/stage.2.dataimport/new_release_structure_nonpolymer.tsv \ 
--sequencetsv /data/celpp/2015/dataset.week.1/stage.2.dataimport/new_release_structure_sequence.tsv \
--pdbblastdb /data/blast-output/current
--compinchi /data/celp/2015/dataset.week.1/stage.2.dataimport/Compinchi-inch.ich \
--crystalph /data/celp/2015/dataset.week.1/stage.2.dataimport/new_release_crystallization_pH.tsv \
--outdir /data/celpp/2015/dataset.week.1/stage.3.blastnfilter
```