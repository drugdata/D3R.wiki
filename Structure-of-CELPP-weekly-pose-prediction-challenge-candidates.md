[gzip]: https://en.wikipedia.org/wiki/Gzip
[tar]: https://en.wikipedia.org/wiki/Tar_(computing)
This page contains the proposed structure of the CELPP weekly pose prediction challenge candidates.  

These candidates have not been prepared, but are merely extracted from the filtering stage [blastnfilter](stage.2.blastnfilter) and stored in a compressed file for easy download. 

## Data file name and type

The data will be made available in a [gzipped][gzip] [tar][tar] file.  The file will be named with the following convention:

### celpp_week#_XXXX.tar.gz

The  __\##__  will denote the week of the year ie 10 and **XXXX** will denote the year ie: 2016.

#### Example

```Bash
celpp_week10_2016.tar.gz
```

## Data file structure

Within the tar file will be the following structure:

```Bash
<pbdid>/
        <target id>.txt
        largest-<target id>_<candidate id>-<candidate ligand id>.pdb
        smallest-<target id>_<candidate id>-<candidate ligand id>.pdb
        holo-<target id>_<candidate id>-<candidate ligand id>.pdb
        apo-<target id>_<candidate id>-<candidate ligand id>.pdb
        lig_<candidate ligand id>.smi 
        lig_<candidate ligand id>.inchi
        lig_<candidate ligand id>.mol
```

#### Example 

```Bash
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