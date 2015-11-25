This directory contains the weekly CELPP runs which involve the additions of sequence(s) to the WWPDB (http://www.wwpdb.org/download/downloads) namely the **new_release_structure_sequence.tsv** and **new_release_structure_nonpolymer.tsv** files along with processing and scoring.


Example Directory
=================

The directory dataset.week.example/ should contain
an example of a full completed week of processing


Directory Structure
===================

The directory structure is as follows:

**\<year\>/dataset.week.#/stage.#.\<task\>**


#### \<year\>
* This will be 4 digit year ie 2015

#### dataset.week.#/
* The # is week of year (1-52) ie 1 for first week of year.

#### stage.#.\<task\>/
* The # will be a numeric value 1+ ie (1,2,3...) and task will be the operation performed.  Currently supported tasks are dataimport, blastnfilter, fred, and fred.scoring

Basically each **stage.#.\<task\>** folder is the output of a processing step.  The \<task\> defines is the label for the task and the # is the step in the overall flow of processing.  The current flow of processing is as follows:

```Bash
                     ---------------------   
                    |  stage.1.dataimport | 
                     ---------------------  
                               ||
                               \/
                     -----------------------
                    |  stage.2.blastnfilter |
                     -----------------------
                               ||
                               \/
                     ------------------------
                    | stage.3.proteinligprep |
                     ------------------------
                       ||                ||
                       \/                \/
                ---------------    ---------------
               |  stage.4.fred |  | stage.4.glide |
                ---------------    ---------------
                       ||                  ||
                       \/                  \/
            ----------------------    -----------------------
           | stage.5.fred.scoring |  | stage.5.glide.scoring |
            ----------------------    -----------------------

```
#### stage.1.dataimport/
* Run by celpprunner import --stage as a cron every Friday night at 801pm.  In this directory several files are downloaded: Components-inchi.ich, new_release_structure_nonpolymer.tsv, new_release_structure_sequence.tsv and new_release_crystallization_pH.tsv


#### [stage.2.blastnfilter/](stage.2.blastnfilter)
* Output in here is output of blastnfilter.py python script which finds candidate molecules eligible for docking

#### [stage.3.proteinligprep/](stage.3.proteinligprep)
* Prepares candidate protein and ligands for docking

#### [stage.4.glide/](stage.4.glide)
* Runs glide docking

#### [stage.5.glide.scoring/](stage.5.glide.scoring)
* Output of runnning scoring scripts on fred output **stage.3.fred** 

In all the steps above when the process starts a **"start"** file should 
be placed in the directory with pid of process and upon completion
a **"complete"** file should be placed.  