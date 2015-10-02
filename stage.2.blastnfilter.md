[blast]: http://blast.ncbi.nlm.nih.gov/Blast.cgi
[d3r]: https://github.com/nbcrrolls/D3R
Stage 2 Blastnfilter
====================

In this stage candidate molecules are filtered via [blast][blast] by the program **blastnfilter.py** found in the [D3R source tree][d3r].  

The output is put in **stage.2.blastnfilter** directory. 


**Example list of output files from blastnfilter.py**

    stage.2.blastnfilter/
                         summary.txt
                         blastnfilter.log
                         X123.txt
                         YDXH.txt
                         .
                         .
    

### summary.txt

As the name implies this file contains summary of **blastnfilter.py** run.  

**Example**

    INPUT SUMMARY
      sequences:                            20
      complexes:                            10
      dockable complexes:                    6
      monomers:                             18
      dockable monomers:                     4
      multimers:                             2
      dockable multimers:                    2

    FILTERING CRITERIA
      No. of query sequences           <=    1
      No. of dockable ligands           =    1
      Percent identity                 >=    0.95
      Percent Coverage                 >=    0.9
      No. of hit sequences             <=    4
      Structure determination method:        x-ray diffraction

### blastnfilter.log


### <pdbid>.txt files


# OLD output
In this stage candidate molecules are filtered via blast.  

The output is put in **stage.2.blastnfilter** directory.  The output consists of one or more **(NAME).csv** files where **(NAME)** is the name of the molecule.  

# OLD output

### Example (NAME).csv in case below 4use.csv

```Bash
Target Information
PDBID,Ligand
4use,R09

Test Information
PDBID,Coverage,Identity,Resolution,Ligand1,Ligand2
2j7t,1.0,1.0,2.0,CA,ACT
4bc6,0.970198675497,1.0,2.20,XZN,EDO
```