[gzip]: https://en.wikipedia.org/wiki/Gzip
[tar]: https://en.wikipedia.org/wiki/Tar_(computing)


# WARNING FORMAT NOT FINALIZED

This page contains the proposed file structure of the CELPP weekly pose prediction challenge candidates.  

These candidates have not been prepared, but are merely extracted from the filtering stage [blastnfilter](stage.2.blastnfilter) and stored in a compressed <https://ucsd-cddi.box.com/celppexampleone> for easy download. 

## Example file

<https://ucsd-cddi.box.com/celppexampleone>

## Data file name and type

The data will be made available in a [gzipped][gzip] [tar][tar] file.  The file will be named with the following convention:

### celpp_weekXX_YYYY.tar.gz

The  **XX**  will denote the week of the year ie 14 and **YYYY** will denote the year ie: 2016.


#### Example

```Bash
celpp_week14_2016.tar.gz
```

The above compressed file will uncompress to a directory with the same name:

```Bash
$ tar -zxf celpp_week14_2016.tar.gz
$ ls -la
drwxrwxr-x. 3 bob bob      73 Mar 31 15:48 .
drwxr-xr-x. 8 bob bob    4096 Mar 31 15:48 ..
drwxrwxr-x. 5 bob bob      55 Mar 31 15:10 celpp_week14_2016
-rw-rw-r--. 1 bob bob 1055052 Mar 31 15:48 celpp_week14_2016.tar.gz
$
```


## Data file structure

Within the [tar][tar] file will be the following structure:

```
readme.txt
<target id>/
        <target id>.txt
        largest-<target id>_<candidate id>-<candidate ligand id>.pdb
        smallest-<target id>_<candidate id>-<candidate ligand id>.pdb
        holo-<target id>_<candidate id>-<candidate ligand id>.pdb
        apo-<target id>_<candidate id>-<candidate ligand id>.pdb
        lig_<target ligand id>.smi 
        lig_<target ligand id>.inchi
        lig_<target ligand id>.mol
.
.
.
```
Definitions of what a **target, candidate, ligand** are can be found [here](Data-Dictionary)

#### Example 

```
.
|-- 5hib
|   |-- 5hib.fasta
|   |-- 5hib.txt
|   |-- apo-5hib_2eb2.pdb
|   |-- holo-5hib_5hg8-634.pdb
|   |-- largest-5hib_5em6-5Q3.pdb
|   |-- lig_63M.inchi
|   |-- lig_63M.mol
|   |-- lig_63M.smi
|   `-- smallest-5hib_4wrg-CSX.pdb
|-- 5hic
|   |-- 5hic.fasta
|   |-- 5hic.txt
|   |-- apo-5hic_2eb2.pdb
|   |-- holo-5hic_5hg8-634.pdb
|   |-- largest-5hic_5can-4ZB.pdb
|   |-- lig_63N.inchi
|   |-- lig_63N.mol
|   |-- lig_63N.smi
|   `-- smallest-5hic_4wrg-CSX.pdb
|-- 5j1z
|   |-- 5j1z.fasta
|   |-- 5j1z.txt
|   |-- apo-5j1z_3t13.pdb
|   |-- holo-5j1z_4eqp-THP.pdb
|   |-- largest-5j1z_3dhq-THP.pdb
|   |-- lig_THP.inchi
|   |-- lig_THP.mol
|   |-- lig_THP.smi
|   `-- smallest-5j1z_4eqp-THP.pdb
`-- readme.txt
```

## Structure of \<target id\>.txt file

```
query, <target id>
ph, <ph value>
ligand, <target ligand id>
inchi, <inchi string of target ligand>
largest, <candidate id>, <candidate ligand id>
smallest, <candidate id>, <candidate ligand id>
holo, <candidate id>, <candidate ligand id>
apo, <candidate id>
```

#### Example

```
query, 5fz3
ph, 7.5
ligand, 7SI
inchi, InChI=1S/C11H12O2/c12-8-3-4-9(13)11-7-2-1-6(5-7)10(8)11/h3-4,6-7,12-13H,1-2,5H2/t6-,7+
largest, 5fz3, 7SI
smallest, 5a1f, OGA
holo, 5fyz, NYK
apo, 5a3p
```
