**genchallengedata.py** takes output from stage.3.blastnfilter and creates directory of challenge data.

This script should generate data that matches the structure defined [here](Structure-of-CELPP-weekly-pose-prediction-challenge-candidates)

**Usage**
```
usage: genchallengedata.py --candidatedir <path to stage.3.blastnfilter> \
                           --pdbdb <path to /data/pdb.extracted> \
                           --outdir <path to stage.4.challengedata/celpp_week#_####/>
```