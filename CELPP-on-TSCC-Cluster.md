[tscc]: http://www.sdsc.edu/support/user_guides/tscc-quick-start.html
[singularity]: https://www.sylabs.io/singularity/
[pdb]: https://www.rcsb.org/
[tar]: https://www.gnu.org/software/tar/
[rsync]: https://en.wikipedia.org/wiki/Rsync
[openeye]: https://www.eyesopen.com/

This page provides steps and tasks to run CELPP on [Triton Shared Computing Cluster (TSCC)][tscc] cluster

### Step 1 Creation of Singularity D3R Image

The easiest way to get CELPP running on [TSCC][tscc] cluster is to create a [Singularity][singularity] image. Instructions for this can be found [here](Creating-D3R-Singularity-image-to-run-D3R-on-compute-clusters)

One above is done, upload this image file to [TSCC][tscc] cluster and put in `~/bin` directory. Then run the following (assuming the image file is named **d3r.img**):

```Bash
chmod a+x ~/bin/d3r.img
``` 

### Step 2 Create a celpp directory on Oasis filesystem

Create the following directories on [TSCC][tscc] Oasis filesystem:

```Bash
/oasis/tscc/scratch/$USER
/oasis/tscc/scratch/$USER/data
/oasis/tscc/scratch/$USER/pdb
/oasis/tscc/scratch/$USER/archive
```
These directories will store the copy of the [pdb][pdb] as well as the outputs of the runs of CELPP.

### Step 3 Create [pdb][pdb] download script

The following script downloads the [pdb][pdb] using [rsync][rsync] and [tars][tar] up the data into a single file for each week since the oasis filesystem has problems with lots of little files. 

Write the following code to a file named `~/bin/pdb-data-updater.sh` on [TSCC][tscc] cluster replacing **\<\>** with valid values like in case of **\<PUT YOUR EMAIL ADDRESS HERE\>**:

```Bash
#!/bin/bash
CONTACTS="<PUT YOUR EMAIL ADDRESS HERE>"

if [ $# -ne 2 ] ; then
  echo "$0 <tmpdir> <base download directory>"
  exit 1
fi

base_dir=$1
pdb_dir_name="pdb.`date +%s`"
pdb_dir_name_tar="${pdb_dir_name}.tar"
pdb_dir="$base_dir/${pdb_dir_name}"

dest_dir="$2/pdb"

#
# TODO: If $dest_dir/latest_pdb exists and points to a
#       pdb entry, need to copy that tar file to
#       $base_dir, uncompress it and move its contents
#       into $pdb_dir folder so that the rsync will
#       run faster
#

rsync -rlpt -v -z --delete --port=33444 \
rsync.rcsb.org::ftp_data/structures/divided/pdb/ $pdb_dir
if [ $? != 0 ]; then
        echo -e "RSYNC failed rsync.rcsb.org::ftp_data/structures/divided/pdb/\n\nSincerely,\n$0"
        exit 1
fi

echo "Tarring $pdb_dir"
cd $base_dir
tar -c $pdb_dir_name > $pdb_dir_name_tar

if [ $? != 0 ] ; then
   echo "Error running tar -c $pdb_dir_name > $pdb_dir_name_tar"
   exit 2
fi

echo "Copying $pdb_dir_name_tar to $dest_dir"
cp $pdb_dir_name_tar $dest_dir/.

if [ $? != 0 ] ; then
  echo "Error running cp $pdb_dir_name_tar $dest_dir/."
  exit 3
fi


echo "Updating latest_pdb symbolic link"
rm $dest_dir/latest_pdb

if [ -e "$dest_dir/latest_pdb" ] ; then
  if [ $? != 0 ] ; then
    echo "Error running rm $dest_dir/latest_pdb"
    exit 4
  fi
fi

ln -s $dest_dir/$pdb_dir_name_tar $dest_dir/latest_pdb

if [ $? != 0 ] ; then
  echo "Error running ln -s $dest_dir/$pdb_dir_name_tar $dest_dir/latest_pdb"
  exit 5
fi

exit 0
```

Make the above script executable by running:

```Bash
chmod a+x ~/bin/pdb-data-updater.sh
```

### Step 4 Create [pdb][pdb] job script to run on [TSCC][tscc]

Write the following to `~/bin/pdb-data-updater.qsub` replacing values within **\<\>** such as **\<ACCOUNT\>** etc.

```Bash
#!/bin/bash

#PBS -q condo
#PBS -N pdbdownload
#PBS -l nodes=1:ppn=1
#PBS -l walltime=4:00:00
#PBS -j oe
#PBS -o /oasis/tscc/scratch/<USER>/celpp/joblogs/pdbdownload.$PBS_JOBID.out
#PBS -w /oasis/tscc/scratch/<USER>/celpp
#PBS -V
#PBS -M <UCSD EMAIL ADDRESS>
#PBS -m abe
#PBS -A <ACCOUNT>

/usr/bin/time -v $HOME/bin/pdb-data-updater.sh /state/partition1/$USER/$PBS_JOBID /oasis/tscc/scratch/$USER/celpp
```

Make the above script executable by running:

```Bash
chmod a+x ~/bin/pdb-data-updater.qsub
```

### Step 5 Add [pdb][pdb] job script to cron

This will run the pdb download at 8pm every Tuesday.

```Bash
0 20 * * 2 /opt/torque/bin/qsub /home/$USER/bin/pdb-data-updater.qsub
```

### Step 6 Setup [Openeye][openeye] license file

For [Openeye][openeye], the license file should be placed in `$HOME` directory and only be visible to the user. 

Name this file `oe_license.txt` and run the following command to restrict visibility:

```Bash
chmod go-rwx $HOME/oe_license.txt
```
Also set the environment variable **OE_LICENSE** to `$HOME/oe_license.txt`. This can be done automatically by adding this to `~/.bash_profile` file:

```Bash
export OE_LICENSE=$HOME/oe_license.txt
```

### Step 7 Create CELPP configuration files

Create the following configuration files in `$HOME` directory:

`box.config` -- [Click here for what to put in this file](Format-of-celpprunner.py-ftpconfig-file)

`rest.config` -- [Click here for what to put in this file](Format-of-celpprunner.py-websiteserviceconfig-file)

`smtp.config` -- [Click here for what to put in this file](Format-of-celpprunner.py-smtpconfig-file) 



