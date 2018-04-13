To run a job at a specific time requires a reservation with the
scheduler and the job has to be tied to that reservation.

users can create reservations with **setres**

```Bash
$ setres --help
Usage: setres [FLAGS] <RES_EXP>
  --about
  --configfile=<FILENAME>
  --format=<FORMAT>
  --help
  --host=<SERVERHOSTNAME>
  --keyfile=<FILENAME>
  --loglevel=<LOGLEVEL>
  --port=<SERVERPORT>
  --version

  -a <ACCOUNT>[:<ACCOUNT>]...
  -A <CHARGEACCOUNT>
  -c <CLASS>[:<CLASS>]...
  -d <TIME_EXP> // DURATION
  -e <TIME_EXP> // ENDTIME
  -f <FEATURE>[:<FEATURE>]...
  -g <GROUP>[:<GROUP>]...
  -j <JOBFEATURE>[:<JOBFEATURE>]...
  -n <NAME>
  -p <PARTITION>
  -q <QOS>[:<QOS>...]
  -r <RES_DESC>
  -s <TIME_EXP> // STARTTIME
  -u <USER>[:<USER>]...
  -x <FLAG>[:<FLAG>]...

(TIME_EXP: [HH[:MM[:SS]]][_MO[/DD[/YY]]] ie 14:30_06/20)
(   or     +[[[DD:]HH:]MM:]SS
(RES_EXP:  ALL | TASKS{==|>=}<TASKCOUNT> | <HOST_REGEX>)
(RES_DESC: [PROCS=<X>][;MEM=<X>][;DISK=<X>][;SWAP=<X>;])
```

```Bash
$ setres -u foo -s 00:00:01_06/11/2014 -d 72:00:00 TASKS==1
reservation 'foo.0' created on 1 node (12 tasks)

$ qsub -l walltime=72:00:00 -W x=FLAGS:ADVERS:foo.0 job.script
```
From TSCC staff:

I don't know of any limitations but a maximum of 10 reservations should
be a good start. Each reservation has to verified at each scheduling
cycle. Many reservations will slow scheduling down.

To see reservations use **showres**:

```Bash
$ showres --help
Usage: showres [FLAGS] [<RESID>]
  --about
  --configfile=<FILENAME>
  --format=<FORMAT>
  --help
  --host=<SERVERHOSTNAME>
  --keyfile=<FILENAME>
  --loglevel=<LOGLEVEL>
  --port=<SERVERPORT>
  --version

  -g // GREP-ABLE OUTPUT
  -n // NODE INFO
  -r // RELATIVE TIME OUTPUT
  -s // SUMMARY
  -v // VERBOSE
```