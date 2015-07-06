# Current Processing on nif1

#### Every Friday at 1 am Pacific Time the following two scripts are run:

* **/usr/local/bin/blast-updater.sh**
  
  This script downloads ftp://ftp.rcsb.org/pub/pdb/derived_data/pdb_seqres.txt.gz
  unzipps it and invokes makeblastdb dumping results in **/data/blast-output/current** which is a symlink
  to **/data/blast-output/pdb_seqres_blast.<seconds since epoch>**

* **/usr/local/bin/pdb-data-updater.sh**
  
  This script performs rsync from rsync.wwpdb.org::ftp_data/structures/divided/pdb/ to **/data/pdb**.
  **/data/pdb** is then copied to **/data/pdb.new** and all files are gunzipped.  Once complete **/data/pdb.new**
  is renamed to **/data/pdb.extracted**

#### Every Saturday at 1 am Pacific Time the following script is run:

* **/usr/local/bin/weekly-new-seq-pdb-updater.sh**

  This script creates a directory **/data/celpp/CURRENT YEAR/dataset.week.current week num**
  bailing if that path exists.  Once created script creates **'start'** file and calls wget to download    
  http://www.wwpdb.org/files/new_release_structure_sequence.tsv
  and
  http://www.wwpdb.org/files/new_release_structure_nonpolymer.tsv
  Once done **'start'** file is removed and **'complete'** file is created if successful

#### NOT IMPLEMENTED -- Every Saturday at 4 am Pacific Time the following script is run:

* **to be decided**

   This script invokes **celpprunner.py** with **--stage blast** flag to run the **blastnfilter**
   operation.  The output of this operation will be written to 
   **/data/celpp/CURRENT YEAR/dataset.week.current week num/stage.2.blastnfilter**

