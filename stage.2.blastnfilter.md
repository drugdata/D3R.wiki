Stage 2 Blastnfilter
====================

In this stage candidate molecules are filtered via blast.  

The output is put in **stage.2.blastnfilter** directory.  The output consists of one or more **(NAME).csv** files where **(NAME)** is the name of the molecule.  

### Format of (NAME).csv

    **hi**

**Example**
```Bash
Target Information
PDBID,Ligand
4use,R09

Test Information
PDBID,Coverage,Identity,Resolution,Ligand1,Ligand2
2j7t,1.0,1.0,2.0,CA,ACT
4bc6,0.970198675497,1.0,2.20,XZN,EDO
```