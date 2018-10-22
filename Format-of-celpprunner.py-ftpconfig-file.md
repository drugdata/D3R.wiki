The `--ftpconfig` parameter of `celpprunner.py` expects a file with the following format:

```Bash
host <HOSTNAME>
user <USERNAME>
pass <PASSWORD>
path <CELPP DIRECTORY>
challengepath <CHALLENGE DIRECTORY>
submissionpath <SUBMISSION DIRECTORY>
```
* **\<HOSTNAME\>**

* **\<USERNAME\>**

* **\<PASSWORD\>**

* **\<CELPP DIRECTORY\>**

* **\<CHALLENGE DIRECTORY\>**

* **\<SUBMISSION DIRECTORY\>**






**Example:**

```Bash
host some.ftp.com
user bob
pass mypass
path /celpp
challengepath /challenge
submissionpath /submissions
```