[gzip]: https://en.wikipedia.org/wiki/Gzip
[tar]: https://en.wikipedia.org/wiki/Tar_(computing)

This page contains the proposed file structure of the CELPP weekly pose prediction challenge results.  

## Data file name and type

It is expected the results should be stored in a [gzipped][gzip] [tar][tar] file.  The file will be named with the following convention:

### celpp_weekXX_YYYY_dockedresults_ZZZZ.tar.gz

The  **XX**  will denote the week of the year ie 14, **YYYY** will denote the year ie: 2016, and ZZZZZ will denote a unique identifier given to each participant.

#### Example

```Bash
celpp_week14_2016_dockedresults_12345.tar.gz
```

The above compressed file will uncompress to a directory with the same name:

```Bash
$ tar -zxf celpp_week14_2016_dockedresults_12345.tar.gz
$ ls -la
drwxrwxr-x. 3 bob bob      73 Mar 31 15:48 .
drwxr-xr-x. 8 bob bob    4096 Mar 31 15:48 ..
drwxrwxr-x. 5 bob bob      55 Mar 31 15:10 celpp_week14_2016_dockedresults_12345
-rw-rw-r--. 1 bob bob 1055052 Mar 31 15:48 celpp_week14_2016_dockedresults_12345.tar.gz
$
```


## Data file structure

Within the [tar][tar] file will be the following structure:

```
<target id>/
        LMCSS-<target id>_<candidate id>_docked.pdb
        LMCSS-<target id>_<candidate id>_docked.mol
        SMCSS-<target id>_<candidate id>_docked.pdb
        SMCSS-<target id>_<candidate id>_docked.mol
        hiResHolo-<target id>_<candidate id>_docked.pdb
        hiResHolo-<target id>_<candidate id>_docked.mol
        hiResApo-<target id>_<candidate id>_docked.pdb
        hiResApo-<target id>_<candidate id>_docked.mol
.
.
.
```
Definitions of **target, candidate, ligand, hiResApo, hiResHolo, LMCSS, & SMCSS** can be found [here](Data-Dictionary)

#### Example 

```
.
|-- 5hib
|   |-- hiResApo-5hib_2eb2_docked.pdb
|   |-- hiResApo-5hib_2eb2_docked.mol
|   |-- hiResHolo-5hib_5hg8_docked.pdb
|   |-- hiResHolo-5hib_5hg8_docked.mol
|   |-- LMCSS-5hib_5em6_docked.pdb
|   |-- LMCSS-5hib_5em6_docked.mol
|   |-- SMCSS-5hib_5em6_docked.pdb
|   `-- SMCSS-5hib_4wrg_docked.mol
|-- 5hic
|   |-- hiResApo-5hic_2eb2_docked.pdb
|   |-- hiResApo-5hic_2eb2_docked.mol
|   |-- hiResHolo-5hic_5hg8_docked.pdb
|   |-- hiResHolo-5hic_5hg8_docked.mol
|   |-- LMCSS-5hic_5can_docked.pdb
|   |-- LMCSS-5hic_5can_docked.mol
|   |-- SMCSS-5hic_4wrg_docked.pdb
|   `-- SMCSS-5hic_4wrg_docked.mol

|-- 5j1z
|   |-- hiResApo-5j1z_3t13_docked.pdb
|   |-- hiResApo-5j1z_3t13_docked.mol
|   |-- hiResHolo-5j1z_4eqp_docked.pdb
|   |-- hiResHolo-5j1z_4eqp_docked.mol
|   |-- LMCSS-5j1z_3dhq_docked.pdb
|   |-- LMCSS-5j1z_3dhq_docked.mol
|   |-- SMCSS-5j1z_4eqp_docked.pdb
|   `-- SMCSS-5j1z_4eqp_docked.mol
```