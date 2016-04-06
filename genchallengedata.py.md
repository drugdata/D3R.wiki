**genchallengedata.py** takes output from stage.3.blastnfilter and creates directory of challenge data.

**Usage**
```
usage: genchallengedata.py --candidatedir <path to stage.3.blastnfilter> \
                           --pdbdb <path to /data/pdb.extracted> \
                           --challengedir <path to stage.4.challengedata/celpp_week#_####/>
                           --outdir <path to stage.4.challengedata>
```