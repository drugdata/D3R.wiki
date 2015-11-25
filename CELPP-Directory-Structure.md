This directory contains the weekly CELPP runs.

The directory **dataset.week.example/** should contain an example of a full completed week of processing

### Directory Structure

The directory structure is as follows:

**\<year\>/dataset.week.#/stage.#.\<task\>**


#### \<year\>
* This will be 4 digit year ie 2015

#### dataset.week.#/
* The # is week of year (1-52) ie 1 for first week of year.

#### stage.#.\<task\>/
* The # will be a numeric value 1+ ie (1,2,3...) and task will be the operation performed.  Currently supported tasks are dataimport, blastnfilter, fred, and fred.scoring

### Directory Structure for week

Basically each **stage.#.\<task\>** folder is the output of a processing step.  The \<task\> defines is the label for the task and the # is the step in the overall flow of processing.  The current flow of processing is as follows:

![CELPP Directory Structure](images/stages.png)

#### stage.1.dataimport/
* Run by [celpprunner.py](celpprunner.py) script with **--stage import** flag as a cron every Friday night at 801pm.  This in this stage several files are downloaded.


#### [stage.2.blastnfilter/](stage.2.blastnfilter)
* Output of [blastnfilter.py](blastnfilter.py) python script which finds candidate molecules eligible for docking.  Also run as a cron every Friday night at 801pm by [celpprunner.py](celpprunner.py) script with **--stage blast**

#### [stage.3.proteinligprep/](stage.3.proteinligprep)
* Prepares candidate protein and ligands for docking via [proteinligprep.py](proteinligprep.py) script

#### [stage.4.glide/](stage.4.glide)
* Runs glide docking via [glide.py](glide.py) script

#### [stage.5.glide.scoring/](stage.5.glide.scoring)
* Output of running [scoring.py](scoring.py) script on glide output **stage.3.glide** 

In all the steps above when the process starts a **"start"** file should 
be placed in the directory with pid of process and upon completion
a **"complete"** file should be placed.  