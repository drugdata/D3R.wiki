[blast]: http://blast.ncbi.nlm.nih.gov/Blast.cgi

Continuous Evaluation for Ligand Pose Prediction (CELPP) is a weekly automated cross-docking challenge enabled by PDB release of small molecule & protein sequences. 

### The CELPP Week

Every Saturday morning the challenge data is prepared and from Sunday morning until Tuesday users can submit results.  Those results are then evaluated Tuesday evening.  

**User Submissions will be allowed starting Sunday morning until Tuesday Afternoon 3PM PDT, (exact times for start still need to be set)**

The figure below shows a cartoon of the CELPP week:

![CELPP Week](images/celppweeksimple.png)

The figure below has a further breakdown of processing occuring during the CELPP week.

![CELPP Week](images/celpp_challenge.png)

### Generation of weekly CELPP data package for pose predictions

Before digging into the guts of CELPP two terms,  **Stages** and **Tasks,** need to be defined.  

A **Task** is a set of processing steps.  **Tasks** are identified by a label (dataimport, blastnfilter, glide...) 

A **Stage** is a set of **tasks** that can be run in parallel.  **Stages** are identified numerically (1,2,3...) and the number denotes the order they are invoked.

CELPP consists of a set of **Stages** that generate the weekly docking challenge data as well as assess the docked submissions.  Below is a breakdown of the **Stages** and **Tasks** performed by CELPP. 

From the file system perspective each **stage.#.\<task\>** folder is the output of a processing step.  The **\<task\>** defines the label/name for the task and the # is the step/**stage** in the overall flow of processing.  

The **Stages** and **Tasks** above are store within directories following this [structure](CELPP-Directory-Structure-Overview)


The current flow of processing is as follows:

![CELPP Directory Structure](images/stages.png)

**NOTE:** pdbextracted doesn't follow the **Stage/Task** convention because it predates [celpprunner.](celpprunner.py)

All the stages below are created by various scripts that are invoked by [celpprunner.py](celpprunner.py)

#### [stage.1.makeblastdb/](stage.1.makeblastdb)
* Run by [celpprunner.py](celpprunner.py) script with **--stage makedb** flag as a cron every Friday night at 901 PM PST.  In this stage [celpprunner.py](celpprunner.py) downloads a sequence file to [stage.1.makeblastdb](stage.1.makeblastdb) directory and then runs [makeblastdb][blast] to create a blast database.

#### [stage.2.dataimport/](stage.2.dataimport)
* Run by [celpprunner.py](celpprunner.py) script with **--stage import** flag as a cron every Friday night at 901 pM PST.  In this stage [celpprunner.py](celpprunner.py) downloads **tsv** files from <http://www.wwpdb.org/files/new_release_structure_sequence.tsv> to the [stage.1.dataimport](stage.1.dataimport) directory. 

#### [stage.3.blastnfilter/](stage.3.blastnfilter)
* Run by [celpprunner.py](celppruner.py) script with **--stage blast** flag as a cron every Friday night at 901 PM PST.  In this stage [celpprunner.py](celppruner.py) runs [blastnfilter.py](blastnfilter.py) and [postanalysis.py](postanalysis.py) python scripts which finds candidate molecules eligible for docking.

#### [stage.4.challengedata/](stage.4.challengedata)
* Run by [celpprunner.py](celppruner.py) script with **--stage challengedata** flag as a cron every Friday night at 901 PM PST.  In this stage [celpprunner.py](celppruner.py) runs [genchallengedata.py](genchallengedata.py) script which prepares challenge data file.

#### [stage.5.proteinligprep/](stage.5.proteinligprep) **DEPRECATED**
* Run by [celpprunner.py](celppruner.py) script with **--stage proteinligprep** flag as a cron every Friday night at 901 PM PST.  In this stage [celpprunner.py](celppruner.py) runs [proteinligprep.py](proteinligprep.py) script which prepares candidate protein and ligands for docking.

#### [stage.6.glide/](stage.6.glide) **DEPRECATED**
* Run by [celpprunner.py](celppruner.py) script with **--stage glide** flag as a cron every Friday night at 901 PM PST.  In this stage [celpprunner.py](celppruner.py) runs [glide.py](glide.py) script which runs glide docking program.

#### [stage.6.\<id\>.extsubmission/](stage.6.\<id\>.extsubmission)
* Downloads external docking results from remote server aka ftp server

#### [stage.7.\<id\>.extsubmission.evaluation/](stage.6.\<id\>.extsubmission.evaluation)
* Contains output of running [evaluate.py](evaluate.py) on external docking results from [stage.6.\<id\>.extsubmission](stage.6.\<id\>.extsubmission)

#### [stage.7.glide.evaluation/](stage.7.glide.evaluation) **DEPRECATED**
* Output of running [evaluate.py](evaluate.py) script on glide output [stage.6.glide](stage.6.glide) 

#### [stage.8.postevaluation/](stage.8.postevaluation)
* Output of running [post_evaluation.py](post_evaluation.py) script on all **evaluation** stages


In all the **stages** above when the process starts a [start](start) file should 
be placed in the directory with pid of process and upon completion
a [complete](complete) file should be placed.  


