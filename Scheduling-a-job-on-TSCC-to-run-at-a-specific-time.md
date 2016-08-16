To run a job at a specific time requires a reservation with the
scheduler and the job has to be tied to that reservation.

users can create reservations, for example

```Bash
$ setres -u foo -s 00:00:01_06/11/2014 -d 72:00:00 TASKS==1
reservation 'foo.0' created on 1 node (12 tasks)

$ qsub -l walltime=72:00:00 -W x=FLAGS:ADVERS:foo.0 job.script
```
From TSCC staff:

I don't know of any limitations but a maximum of 10 reservations should
be a good start. Each reservation has to verified at each scheduling
cycle. Many reservations will slow scheduling down.