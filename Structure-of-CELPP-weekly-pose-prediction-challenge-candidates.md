[gzip]: https://en.wikipedia.org/wiki/Gzip
[tar]: https://en.wikipedia.org/wiki/Tar_(computing)
[example]: https://ucsd-cddi.box.com/celppexample


# WARNING FORMAT NOT FINALIZED

This page contains the proposed file structure of the CELPP weekly pose prediction challenge candidates.  

These candidates have not been prepared, but are merely extracted from the filtering stage [blastnfilter](stage.2.blastnfilter) and stored in a compressed [file][example] for easy download. 

## Example file (WARNING NOT FINAL VERSION)

<https://ucsd-cddi.box.com/celppexample>

## Data file name and type

The data will be made available in a [gzipped][gzip] [tar][tar] file.  The file will be named with the following convention:

### celpp_weekXX_YYYY.tar.gz

The  **XX**  will denote the week of the year ie 10 and **YYYY** will denote the year ie: 2016.


#### Example

```Bash
celpp_week10_2016.tar.gz
```

The above compressed file will uncompress to a directory with the same name:

```Bash
$ tar -zxf celpp_week10_2016.tar.gz
$ ls -la
drwxrwxr-x. 3 bob bob      73 Mar 31 15:48 .
drwxr-xr-x. 8 bob bob    4096 Mar 31 15:48 ..
drwxrwxr-x. 5 bob bob      55 Mar 31 15:10 celpp_week10_2016
-rw-rw-r--. 1 bob bob 1055052 Mar 31 15:48 celpp_week10_2016.tar.gz
$
```


## Data file structure

Within the [tar][tar] file will be the following structure:

```
<target id>/
        <target id>.txt
        largest-<target id>_<candidate id>-<candidate ligand id>.pdb
        smallest-<target id>_<candidate id>-<candidate ligand id>.pdb
        holo-<target id>_<candidate id>-<candidate ligand id>.pdb
        apo-<target id>_<candidate id>-<candidate ligand id>.pdb
        lig_<candidate ligand id>.smi 
        lig_<candidate ligand id>.inchi
        lig_<candidate ligand id>.mol
```
Definitions of what a **target, candidate, ligand** are can be found [here](Data-Dictionary)

#### Example 

```
.
|-- 5a0i
|   |-- 5a0i.txt
|   |-- apo-5a0i_5a0k.pdb
|   |-- holo-5a0i_5a0j-PPV.pdb
|   |-- largest-5a0i_5a0i-PPV.pdb
|   |-- lig_PPV.inchi
|   |-- lig_PPV.mol
|   |-- lig_PPV.smi
|   `-- smallest-5a0i_5a0j-PPV.pdb
|-- 5a0i.tar
|-- 5fyy
|   |-- 5fyy.txt
|   |-- apo-5fyy_5a3p.pdb
|   |-- holo-5fyy_5fyz-NYK.pdb
|   |-- largest-5fyy_5fyy-N6Y.pdb
|   |-- lig_N6Y.inchi
|   |-- lig_N6Y.mol
|   |-- lig_N6Y.smi
|   `-- smallest-5fyy_5a1f-OGA.pdb
|-- 5fyy.tar
|-- 5fz3
|   |-- 5fz3.txt
|   |-- apo-5fz3_5a3p.pdb
|   |-- holo-5fz3_5fyz-NYK.pdb
|   |-- largest-5fz3_5fz3-7SI.pdb
|   |-- lig_7SI.inchi
|   |-- lig_7SI.mol
|   |-- lig_7SI.smi
|   `-- smallest-5fz3_5a1f-OGA.pdb
`-- 5fz3.tar
```

## Structure of \<target id\>.txt file

```
query, <target id>
ph, <ph value>
ligand, <candidate ligand id>
inchi, <inchi string of candidate ligand>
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
