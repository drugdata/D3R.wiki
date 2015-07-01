Welcome to the D3R wiki!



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
  
# Directory structure
  
CELPP Data Directory
====================

This directory /data contains CELPP weekly processing and analysis.

Basically every friday morning under user d3r the script:

/usr/local/bin/blast-updater.sh 

runs which creates a directory:
/data/blast-output/pdb_seqres_blast.(seconds since epoch)

The above script also downloads 

ftp://ftp.rcsb.org/pub/pdb/derived_data/pdb_seqres.txt.gz

unzips it and then runs makeblastdb putting its output in the directory 
created above.  If successful the script then creates complete file.


Contents of /data directory
===========================

blast-output/
   Directory that contains blast of pdb.  Within is a symlink current that
   points to latest pdb_seqres_blast.(seconds since epoch) directory.

pdb/
   Contains raw download via rsync of protein database by 
   /usr/local/bin/pdb-data-updater.sh  Every week this folders get replaced.

pdb-extracted/
   Unzipped version of pdb/ folder.  Every week this folder gets replaced.

celpp/
   Where the blastnfilter, docking, and scoring of newest data into pdb is
   done.
