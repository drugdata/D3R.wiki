This page provides a more detailed breakdown of how CELPP works.  CELPP is run weekly and its output is stored as flat files.  

CELPP consists of several **stages** of processing and within each **stage** are a set of **tasks.** **Tasks** within the same **stage** can be run in parallel.  The **stages** are denoted numerically by the order they are run.  The **tasks** are given text labels.  

From the file system perspective each **stage.#.\<task\>** folder is the output of a processing step.  The \<task\> defines is the label for the task and the # is the step or **stage** in the overall flow of processing.  The current flow of processing is as follows:

![CELPP Directory Structure](images/stages.png)

All the stages below are created by various scripts that are invoked by [celpprunner.py](celpprunner.py)

#### [stage.1.dataimport/](stage.1.dataimport)
* Run by [celpprunner.py](celpprunner.py) script with **--stage import** flag as a cron every Friday night at 801pm.  In this stage [celpprunner.py](celpprunner.py) downloads several files to the [stage.1.dataimport](stage.1.dataimport) directory. 

#### [stage.2.blastnfilter/](stage.2.blastnfilter)
* Output of [blastnfilter.py](blastnfilter.py) python script which finds candidate molecules eligible for docking.

#### [stage.3.proteinligprep/](stage.3.proteinligprep)
* Prepares candidate protein and ligands for docking via [proteinligprep.py](proteinligprep.py) script.

#### [stage.4.glide/](stage.4.glide)
* Runs glide docking via [glide.py](glide.py) script

#### [stage.5.glide.scoring/](stage.5.glide.scoring)
* Output of running [scoring.py](scoring.py) script on glide output [stage.4.glide](stage.4.glide) 

In all the **stages** above when the process starts a [start](start) file should 
be placed in the directory with pid of process and upon completion
a [complete](complete) file should be placed.  