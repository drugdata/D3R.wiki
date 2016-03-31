[gzip]: https://en.wikipedia.org/wiki/Gzip
[tar]: https://en.wikipedia.org/wiki/Tar_(computing)
This page contains the proposed structure of the CELPP weekly pose prediction challenge candidates.  

These candidates have not been prepared, but are merely extracted from the filtering stage [blastnfilter](stage.2.blastnfilter) and stored in a compressed file for easy download. 

### Data file name and type

The data will be made available in a [gzipped][gzip] [tar][tar] file.  The file will be named with the following convention:

**celpp_week#_XXXX.tar.gz**

The **#** will denote the week of the year ie 10 and **XXXX** will denote the year ie: 2016.

**Example:**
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
