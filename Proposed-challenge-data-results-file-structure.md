[gzip]: https://en.wikipedia.org/wiki/Gzip
[tar]: https://en.wikipedia.org/wiki/Tar_(computing)

This page contains the proposed file structure of the CELPP weekly pose prediction challenge results.  


## Example file

TODO: Need to add

## Data file name and type

It is expected the results should be stored in a [gzipped][gzip] [tar][tar] file.  The file will be named with the following convention:

### celpp_weekXX_YYYY_dockedresults_ZZZZ.tar.gz

The  **XX**  will denote the week of the year ie 14, **YYYY** will denote the year ie: 2016, and ZZZZ will denote a unique identifier given to each participant.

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
-rw-rw-r--. 1 bob bob 1055052 Mar 31 15:48 celpp_week14_2016.tar.gz
$
```


## Data file structure

Within the [tar][tar] file will be the following structure:

```
<target id>/
        
        largest-<target id>_<candidate id>-<candidate ligand id>_docked.pdb
        largest-<target id>_<candidate id>-<candidate ligand id>_docked.mol
        smallest-<target id>_<candidate id>-<candidate ligand id>_docked.pdb
        smallest-<target id>_<candidate id>-<candidate ligand id>_docked.mol
        holo-<target id>_<candidate id>-<candidate ligand id>_docked.pdb
        holo-<target id>_<candidate id>-<candidate ligand id>_docked.mol
        apo-<target id>_<candidate id>-<candidate ligand id>_docked.pdb
        apo-<target id>_<candidate id>-<candidate ligand id>_docked.mol
.
.
.
```
Definitions of **target, candidate, ligand, apo, holo, largest, & smallest** can be found [here](Data-Dictionary)

#### Example 

```
.
|-- 5hib
|   |-- apo-5hib_2eb2_docked.pdb
|   |-- apo-5hib_2eb2_docked.mol
|   |-- holo-5hib_5hg8-634_docked.pdb
|   |-- largest-5hib_5em6-5Q3_docked.pdb
|   `-- smallest-5hib_4wrg-CSX_docked.pdb
|-- 5hic
|   |-- apo-5hic_2eb2_docked.pdb
|   |-- holo-5hic_5hg8-634_docked.pdb
|   |-- largest-5hic_5can-4ZB_docked.pdb
|   `-- smallest-5hic_4wrg-CSX_docked.pdb
|-- 5j1z
|   |-- apo-5j1z_3t13_docked.pdb
|   |-- holo-5j1z_4eqp-THP_docked.pdb
|   |-- largest-5j1z_3dhq-THP_docked.pdb
|   `-- smallest-5j1z_4eqp-THP_docked.pdb
```



Structure of data
=================

Below is a definition of the files and directories within this tar file:

[file or directory <text within denote values that change>]

  -- Definition
 
[<target id>]/
        [largest-<target id>_<candidate id>-<candidate ligand id>_docked.pdb]

               TODO: ADD DEFINITION HERE

        [largest-<target id>_<candidate id>-<candidate ligand id>_docked.mol]

               TODO: ADD DEFINITION HERE

        [smallest-<target id>_<candidate id>-<candidate ligand id>_docked.pdb]

               TODO: ADD DEFINITION HERE

        [smallest-<target id>_<candidate id>-<candidate ligand id>_docked.mol]

               TODO: ADD DEFINITION HERE

        [holo-<target id>_<candidate id>-<candidate ligand id>_docked.pdb]

               TODO: ADD DEFINITION HERE

        [holo-<target id>_<candidate id>-<candidate ligand id>_docked.mol]

               TODO: ADD DEFINITION HERE

 
        [apo-<target id>_<candidate id>-<candidate ligand id>_docked.pdb]

               TODO: ADD DEFINITION HERE

        [apo-<target id>_<candidate id>-<candidate ligand id>_docked.mol]

               TODO: ADD DEFINITION HERE