# Current cronjobs on nif1

#### Every Friday at 101 am Pacific Time the following script is run:

* **/usr/local/bin/blast-updater.sh**
  
  This script downloads ftp://ftp.rcsb.org/pub/pdb/derived_data/pdb_seqres.txt.gz
  unzipps it and invokes makeblastdb dumping results in **/data/blast-output/current** which is a symlink
  to **/data/blast-output/pdb_seqres_blast.<seconds since epoch>**

#### Every Tuesday at 801 pm Pacific Time the following script is run:

* **/usr/local/bin/pdb-data-updater.sh**
  
  This script performs rsync from rsync.wwpdb.org::ftp_data/structures/divided/pdb/ to **/data/pdb**.
  **/data/pdb** is then copied to **/data/pdb.new** and all files are gunzipped.  Once complete **/data/pdb.new**
  is renamed to **/data/pdb.extracted**

#### Every Friday at 801 pm Pacific Time the following script is run:

* **/usr/local/bin/weekly-new-seq-pdb-updater.sh**

  This script creates a directory **/data/celpp/CURRENT YEAR/dataset.week.current week num**
  bailing if that path exists.  Once created script creates **'start'** file and calls wget to download    
  http://www.wwpdb.org/files/new_release_structure_sequence.tsv
  and
  http://www.wwpdb.org/files/new_release_structure_nonpolymer.tsv
  Once done **'start'** file is removed and **'complete'** file is created if successful

#### Every Friday at 830 pm Pacific Time the following script is run:

* **celpprunner.py**

   **celpprunner.py** is run with **--stage import,blast** flag to run the **import & blastnfilter**
   operations.  The output of this operation will be written to 
   **/data/celpp/CURRENT YEAR/dataset.week.current week num/stage.1.compinchi**
   AND
   **/data/celpp/CURRENT YEAR/dataset.week.current week num/stage.2.blastnfilter**

#### NOT IMPLEMENTED -- Every 4 hours following script is run:

* **to be decided**

   This script invokes **celpprunner.py** with **--stage dock** flag to run the docking
   operations (currently only **fred**) writing the results to:
   **/data/celpp/CURRENT YEAR/dataset.week.current week num/stage.3.fred**

#### NOT IMPLEMENTED -- Every 4 hours following script is run:

* **to be decided**

   This script invokes **celpprunner.py** with **--stage score** flag to run the scoring
   operations (currently only **fred**) writing the results to:
   **/data/celpp/CURRENT YEAR/dataset.week.current week num/stage.4.fred.scoring**

