**post_evaluation.py** is a commandline tool that examines all evaluation stages passed in via **-e** flag and generates summary reports that are written to **\<outdir\>**

Output from calling **post_evaluation.py --help**
```Bash
usage: post_evaluation.py [-h] [-e PATH] [-c PATH] [--stageprefix STAGEPREFIX]
                          [--evaluationsuffix EVALUATIONSUFFIX]
                          outdir

              Summarizes results for all docking evaluations
              passed into script
    

positional arguments:
  outdir                PATH where we will run the evaluate stage

optional arguments:
  -h, --help            show this help message and exit
  -e PATH, --evaluationdir PATH
                        PATH where we could find the evaluation stage output
  -c PATH, --challengedir PATH
                        PATH to celpp week directory under challenge task
  --stageprefix STAGEPREFIX
                        Evaluation task dir prefix (default stage.7.)
  --evaluationsuffix EVALUATIONSUFFIX
                        Evaluation task dir suffix regex(default
                        .extsubmission.evaluation$|.evaluation$)

```