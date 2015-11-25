
**postanalysis.py** analyzes the results from [blastnfilter.py](blastnfilter.py) to generate an [excel summary file](dockable.xlsx). 

**Usage**
```BASH
usage: postanalysis.py [-h] --compinchi COMPINCHI dir

positional arguments:
  dir                   stage.2.blastnfilter directory

optional arguments:
  -h, --help            show this help message and exit
  --compinchi COMPINCHI
                        Path to Components-inchi.ich file
```

**Example list of output files from postanalysis.py**

         <dir>/
               dockable.xlsx

    
**Breakdown of files output from postanalysis.py**

[dockable.xlsx](dockable.xlsx)