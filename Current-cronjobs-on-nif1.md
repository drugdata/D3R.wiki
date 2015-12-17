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

* **celpprunner.py**

   **celpprunner.py** is run with **--stage import,blast,proteinligprep,glide** flag to run the **import, blastnfilter, proteinligprep, and glide docking stages**
   operations. This script creates a directory **/data/celpp/CURRENT YEAR/dataset.week.current week num**  

   The output of this operation will be written to these directories:

   **/data/celpp/CURRENT YEAR/dataset.week.current week num/stage.1.dataimport**   
   **/data/celpp/CURRENT YEAR/dataset.week.current week num/stage.2.blastnfilter**
   **/data/celpp/CURRENT YEAR/dataset.week.current week num/stage.3.proteinligprep**
   **/data/celpp/CURRENT YEAR/dataset.week.current week num/stage.4.glide**
