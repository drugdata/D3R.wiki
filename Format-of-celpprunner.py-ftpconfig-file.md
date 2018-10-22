[ftp]: https://en.wikipedia.org/wiki/File_Transfer_Protocol

The `--ftpconfig` parameter of [celpprunner.py](celpprunner.py) expects a file with the following format:

```Bash
host <HOSTNAME>
user <USERNAME>
pass <PASSWORD>
path <CELPP DIRECTORY>
challengepath <CHALLENGE DIRECTORY>
submissionpath <SUBMISSION DIRECTORY>
```
* **\<HOSTNAME\>**

   Address of of the [ftp][ftp] server. This can be an ip address or a domain name

* **\<USERNAME\>**

   Username to use to authenticate with the [ftp][ftp] server.

* **\<PASSWORD\>**

   Password to use to authenticate with the [ftp][ftp] server.

* **\<CELPP DIRECTORY\>**

   Directory on remote server where backup data from the CELPP processing is uploaded by each task. This directory structure will mimic the structure for CELPP ie `<YEAR>/dataset.week.<#>/stage.1...`

* **\<CHALLENGE DIRECTORY\>**

   Directory where [challenge data packages](Challenge-data-file-structure) are uploaded to.

* **\<SUBMISSION DIRECTORY\>**

   Directory where users upload their docking submissions.

**Example:**

```Bash
host some.ftp.com
user bob
pass mypass
path /celpp
challengepath /challenge
submissionpath /submissions
```

**NOTE:** More information about this can be found by running `celpprunner.py --help`