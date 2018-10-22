**celpprunner.py** is a commandline tool to run the 11 stages of CELPP processing pipeline.

Documentation from calling **celpprunner.py -h**:

```Bash
usage: celpprunner.py [-h] [--email EMAIL] [--summaryemail SUMMARYEMAIL]
                      [--createweekdir] [--customweekdir] --stage STAGE
                      [--blastnfilter BLASTNFILTER]
                      [--blastnfiltertimeout BLASTNFILTERTIMEOUT]
                      [--evaluationtimeout EVALUATIONTIMEOUT]
                      [--evaluationtimeoutkilldelay EVALUATIONTIMEOUTKILLDELAY]
                      [--postanalysis POSTANALYSIS]
                      [--proteinligprep PROTEINLIGPREP]
                      [--genchallenge GENCHALLENGE]
                      [--chimeraprep CHIMERAPREP] [--glide GLIDE]
                      [--vina VINA] [--evaluation EVALUATION]
                      [--postevaluation POSTEVALUATION] [--pdbdb PDBDB]
                      [--compinchi COMPINCHI] [--pdbfileurl PDBFILEURL]
                      [--makeblastdb MAKEBLASTDB] [--pdbsequrl PDBSEQURL]
                      [--rdkitpython RDKITPYTHON]
                      [--log {DEBUG,INFO,ERROR,ERROR,CRITICAL}]
                      [--smtpconfig SMTPCONFIG] [--skipimportwait]
                      [--importsleep IMPORTSLEEP] [--importretry IMPORTRETRY]
                      [--extsleep EXTSLEEP] [--extretry EXTRETRY]
                      [--ftpconfig FTPCONFIG]
                      [--websiteserviceconfig WEBSITESERVICECONFIG]
                      [--version]
                      celppdir

              Version 1.11.0

              Runs the 11 stages (makedb, import, blast, challengedata,
              proteinligprep, chimeraprep, extsubmission, glide, vina,
              evaluation, & postevaluation) of CELPP processing pipeline
              (http://www.drugdesigndata.org)

              CELPP processing pipeline relies on a set of directories
              with specific structure. The pipeline runs a set of stages
              Each stage has a numerical value and a name. The numerical
              value denotes order and the stage name identifies separate
              tasks to run in the stage.

              The filesystem structure of the stage is:

              stage.<stage number>.<task name>

              The stage(s) run are defined via the required --stage flag.

              To run multiple stages serially just pass a comma delimited
              list to the --stage flag. Example: --stage import,blast

              NOTE:  When running multiple stages serially the program will
                     not run subsequent stages if a task in a stage fails.
                     Also note order matters, ie putting blast,import will
                     cause celpprunner.py to run blast stage first.

              This program drops a pid lockfile
              (celpprunner.<stage>.lockpid) in celppdir to prevent duplicate
              invocation.

              When run, this program will examine the stage and see
              if work can be done.  If stage is complete or previous
              steps have not completed, the program will exit silently.
              If previous steps have failed or current stage already
              exists in an error or uncomplete state then program will
              report the error via email using addresses set in --email
              and in --summaryemail flag. Errors will also be reported
              via stderr/stdout. The program will also exit with nonzero
              exit code.

              This program utilizes simple token files to denote stage
              completion.  If within the stage directory there is a:

              'complete' file - then stage is done and no other
                                checking is done.

              'error' file - then stage failed.

              'start' file - then stage is running.

              Notification of stage start and end will be sent to
              addresses set via --email flag and only errors will
              be sent to addresses in --summaryemail.

              Emails are sent via smtp which can be configured via
              --smtpconfig parameter which takes a configuration
              file in the following format:

              [smtp]
              host = smtp.foo.com
              port = 1234
              user = bob
              password = somepass
              from_address = no-reply@foo.com
              replyto_address = reply@foo.com

              Unless --customweekdir is set, this program will
              examine the 'celppdir' (last argument passed on
              commandline) to find the latest directory with this path:

              <year>/dataset.week.#

              The program will find the latest <year> and within
              that year the dataset.week.# with highest #.  The output
              directories created will be put within this directory.

              Setting --customweekdir will cause program to use 'celppdir'
              path.

              Setting the --createweekdir flag will instruct this
              program to create a new directory for the current
              celpp week/year before running any stage processing.

              NOTE: CELPP weeks start on Friday and end on Thursday
                    and week # follows ISO8601 rules so week numbers
                    at the end and start of the year are a bit
                    wonky.

              Breakdown of behavior of program is defined by
              value passed with --stage flag:

              If --stage 'createchallenge'

              This is NOT a stage, but has the same effect as
              calling --stage makedb,import,blast,challengedata
              The four stages that need to run to generate the challenge
              data package.

              If --stage 'makedb'

              In this stage the file pdb_seqres.txt.gz is downloaded from
              an ftp site set by --pdbsequrl.
              This file is then gunzipped and NCBI makeblastdb
              (set by --makeblastdb) is run on it to create a blast
              database.  The files are stored in stage.1.makeblastdb

              If --stage 'import'

              In this stage 4 files are downloaded from urls specified
              by --compinchi and --pdbfileurl flags on the commandline
              into stage.2.dataimport directory.

              The tsv files are (--pdbfileurl flag sets url to
              download these files from):

              new_release_structure_nonpolymer.tsv
              new_release_structure_sequence_canonical.tsv
              new_release_crystallization_pH.tsv

              The Components ich file is (--compinchi flag sets base url to
              download this file from):

              Components-inchi.ich

              This stage will just wait and retry if any of the tsv files
              have NOT been updated since the start of the current
              celpp week as determined by a HEAD request. To bypass
              this delay add --skipimportwait flag.  --importsleep denotes
              the time to wait before re-examining the update time of the
              tsv files and --importretry sets number of times to retry
              before giving up.

              If --stage 'blast'

              Verifies stage.2.dataimport exists and has 'complete'
              file.  Also verifies stage.1.makeblastdb exists and has
              'complete' file.  If both conditions are met then the
              'blast' stage is run which invokes script set by
              --blastnfilter flag and output stored in
              stage.3.blastnfilter.
              Requires --pdbdb to be set to a directory with valid PDB
              database files.

              Note: --blastnfilter script is killed after time set with
              --blastnfiltertimeout flag.

              If --stage 'challengedata'

              Verifies stage.3.blastnfilter exists and has 'complete'
              file.  If complete, this stage runs which invokes program
              set in --genchallenge flag to create a challenge dataset
              file.  The --pdbdb flag must also be set when calling this
              stage. If --ftpconfig is set with challengepath field then
              this stage will also upload the challenge dataset tarfile
              to the ftp server with path set by challengepath.  The
              code will also upload a latest.txt file containing name
              of the tarfile to the same destination overwriting any
              latest.txt file that already exists.

              Example file for --ftpconfig:

              host some.ftp.com
              user bob
              pass mypass
              path /celpp
              challengepath /challenge
              submissionpath /submissions

              If --stage 'chimeraprep'

              Verifies stage.4.challengedata exists and has 'complete'
              file.  If complete, this stage runs which invokes program
              set in --chimeraprep flag to prepare pdb and inchi files
              storing output in stage.5.chimeraprep.  --pdbdb flag
              must also be set when calling this stage.

              If --stage 'proteinligprep'

              Verifies stage.4.challengedata exists and has 'complete'
              file.  If complete, this stage runs which invokes program
              set in --proteinligprep flag to prepare pdb and inchi files
              storing output in stage.5.proteinligprep.  --pdbdb flag
              must also be set when calling this stage.

              If --stage 'extsubmission'

              Connects to server specified by --ftpconfig and downloads
              external docking submissions from submissionpath on remote
              server.

              Submissions should be named:

              celpp_weekXX_YYYY_dockedresults_ZZZZ.tar.gz as documented here:

              https://github.com/drugdata/d3r/wiki/Proposed-challenge-docked              -results-file-structure

              For each submission a directory named stage.X.ZZZZ.extsubmission
              will be created and uncompressed contents of package will be
              stored in that directory.  If data does not conform properly
              'error' file will be placed in directory denoting failure

              If --stage 'glide'

              Verifies stage.5.proteinligprep exists and has a 'complete'
              file within it.  If complete, this stage runs which invokes
              program set in --glide flag to perform docking via glide
              storing output in stage.6.glide

              If --stage 'vina'

              Verifies stage.5.proteinligprep exists and has a 'complete'
              file within it.  If complete, this stage runs which invokes
              program set in --vina flag to perform docking via AutoDock Vina
              storing output in stage.6.autodockvina

              If --stage 'evaluation'

              Finds all stage.6.<algo> directories with 'complete'
              files in them which do not end in name 'webdata' and runs
              script set via --evaluation parameter storing the result of
              the script into stage.7.<algo>.evaluation. --pdbdb flag
              must also be set when calling this stage. If
               --websiteserviceconfig is set to a config file then the
               results of the evaluation will be persisted to the website
               REST service defined in the config file that should
               have this format:

              Example --websiteserviceconfig config file:

              [websiteservice]

              url =  https://blah.com/api/1/d3r/celpp
              apikey = asdlkjas
              basicauth_user = joe
              basicauth_password = secret123
              source = dev
              portal_name = d3r
              timeout = 5

              NOTE: basicauth_user and basicauth_password are optional and
                    only needed if HTTP Basic Authentication is required.
                    Also if timeout is omitted the default
                    is 0.001 seconds

              If --stage 'postevaluation'

              Finds all stage.7.<algo>.evaluation directories and
               runs script set via --postevaluation parameter storing a
              summary of found docking evaluations into
              stage.8.postevaluation into a file named summary.txt and a set
              of files with name Overall_RMSD_<candidate_type>.csv.
              In addition, results will be emailed to people in
              --summaryemail and --email lists. If --websiteserviceconfig
              is set to a config file then completion of evaluation will be
              posted to the website REST service defined in the config file
               described in see 'evaluation' section above.

              

positional arguments:
  celppdir              Base celpp directory

optional arguments:
  -h, --help            show this help message and exit
  --email EMAIL         Comma delimited list of email addresses to receive an
                        email when each task starts and ends
  --summaryemail SUMMARYEMAIL
                        Comma delimited list of email addresses toreceive an
                        email summarizing docking evaluations and when a task
                        fails
  --createweekdir       Create new celpp week directory before running stages
  --customweekdir       Use directory set in celppdir instead of looking for
                        latest weekdir. NOTE: --createweekdir will create a
                        dataset.week.# dir under celppdir
  --stage STAGE         Comma delimited list of stages to run. Valid STAGES =
                        {makedb, import, blast, challengedata,chimeraprep,
                        proteinligprep, extsubmission, glide, vina,
                        evaluation, createchallenge, postevaluation,}
  --blastnfilter BLASTNFILTER
                        Path to BlastnFilter script (default blastnfilter.py)
  --blastnfiltertimeout BLASTNFILTERTIMEOUT
                        Time in seconds script is allowed to run beforebeing
                        killed (default 86400)
  --evaluationtimeout EVALUATIONTIMEOUT
                        Time in seconds script is allowed to run beforeSIGTERM
                        is sent (default 43200)
  --evaluationtimeoutkilldelay EVALUATIONTIMEOUTKILLDELAY
                        Time in seconds script after SIGTERM is sentwhen
                        SIGKILL is sent(default 120)
  --postanalysis POSTANALYSIS
                        Path to PostAnalysis script (default postanalysis.py)
  --proteinligprep PROTEINLIGPREP
                        Path to proteinligprep script (default
                        proteinligprep.py)
  --genchallenge GENCHALLENGE
                        Path to genchallengedata script (default
                        genchallengedata.py)
  --chimeraprep CHIMERAPREP
                        Path to chimera_proteinligprep script (default
                        chimera_proteinligprep.py)
  --glide GLIDE         Path to glide docking script (default glidedocking.py)
  --vina VINA           Path to auto dock vina docking script (default
                        vinadocking.py)
  --evaluation EVALUATION
                        Path to evaluation script (default evaluate.py)
  --postevaluation POSTEVALUATION
                        Path to post evaluation script (default
                        post_evaluation.py)
  --pdbdb PDBDB         Path to PDB database files (default /data/pdb)
  --compinchi COMPINCHI
                        URL to download Components-inchi.ich file fortask
                        stage dataimport (default http://ligand-
                        expo.rcsb.org/)
  --pdbfileurl PDBFILEURL
                        URL to download new_release_structure_nonpolymer.tsv,
                        new_release_structure_sequence_canonical.tsv, and
                        new_release_crystallization_pH.tsv files for task
                        stage dataimport (default http://www.wwpdb.org/files)
  --makeblastdb MAKEBLASTDB
                        Path to NCBI Blast makeblastdb program ie
                        /usr/bin/makeblastdb (default makeblastdb)
  --pdbsequrl PDBSEQURL
                        ftp url to download rcsb sequences file (default ftp:/
                        /ftp.rcsb.org/pub/pdb/derived_data/pdb_seqres.txt.gz
  --rdkitpython RDKITPYTHON
                        Path to directory containing python with new rdkit
                        installed
  --log {DEBUG,INFO,ERROR,ERROR,CRITICAL}
                        Set the logging level (default ERROR)
  --smtpconfig SMTPCONFIG
                        File containing configuration to connect to smtp
                        server. If set any emails sent will use this
                        configuration. Also if set this valueignores values
                        set in --smtp and --smtpport
  --skipimportwait      Normally the import stage will wait if any of the tsv
                        files have not been updated since thestart of the
                        current celpp week. Setting this flag bypasses this
                        delay and downloads thefiles
  --importsleep IMPORTSLEEP
                        Number of seconds to wait before re-checking tsv files
                        to see if they have been updated in the import stage
                        (default 600)
  --importretry IMPORTRETRY
                        Number of times import stage should check if tsv files
                        have been updated (default 60, or 10 hours with
                        default --importsleep set to 600 seconds)
  --extsleep EXTSLEEP   Number of seconds to wait before trying to get list of
                        external submissions from remote server (default 600)
  --extretry EXTRETRY   Number of times extsubmission should try to get list
                        of external submissions from remote server (default
                        10)
  --ftpconfig FTPCONFIG
                        File containing configuration to connect to ftp
                        server. If set, data from stages run during this
                        invocation will be uploaded after the stage completes.
                        Format is same as ncftp config files with two added
                        fields (path, challengepath, submissionpath) SEE:
                        description of challengedata stage above for example
                        file
  --websiteserviceconfig WEBSITESERVICECONFIG
                        File containing configuration to connect to website
                        REST services. If set evaluation results in evaluation
                        stage will be persisted to REST service
  --version             show program's version number and exit
```