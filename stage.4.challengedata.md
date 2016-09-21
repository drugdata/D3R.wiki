This directory contains output from [genchallengedata.py](genchallengedata.py) script which takes candidates from [stage.3.blastnfilter](stage.3.blastnfilter) and generates a sub directory representing the challenge data.

In addition this **stage** will also generate the **celpp_week<weeknumber>_<year>.tar.gz** below with the **final.log** omitted from the tarball. If **celpprunner.py** is run with **--ftpconfig** set then this tarball will be uploaded to the ftp server.

```
stage.4.challengedata/
                      start
                      complete
                      genchallengedata.py.stderr
                      genchallengedata.py.stdout
                      celpp_week<weeknumber>_<year>.tar.gz
                      celpp_week<weeknumber>_<year>/
                                                     final.log
                                                     readme.txt
                                                     new_release_crystallization_pH.tsv
                                                     new_release_structure_nonpolymer.tsv
                                                     new_release_structure_sequence.tsv
                                                     <target id>/
                                                                 <target id>.txt
                                                                 <target id>.fasta
                                                                 LMCSS-<target id>_<candidate id>-<candidate ligand id>.pdb
                                                                 SMCSS-<target id>_<candidate id>-<candidate ligand id>.pdb
                                                                 hiResHolo-<target id>_<candidate id>-<candidate ligand id>.pdb
                                                                 hiResApo-<target id>_<candidate id>-<candidate ligand id>.pdb
                                                                 hiTanimoto-<target id>_<candidate id>-<candidate ligand id>.pdb

                                                                 lig_<target ligand id>.smi 
                                                                 lig_<target ligand id>.inchi
                                                                 lig_<target ligand id>.mol
                                                                 .
                                                                 .
                                                                 .     
```