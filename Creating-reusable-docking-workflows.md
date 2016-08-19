[singularity]: http://singularity.lbl.gov/
[vina]: http://vina.scripps.edu/
# Goal

The aim is to enable a system that lets external groups create a docking workflow that can easily be used by others. 

# Proposed solution

To use [Singularity][singularity] (http://singularity.lbl.gov/) to create portable docking workflows. 

[Singularity][singularity] lets the workflow developer create an environment to run their application with all needed dependencies.  

Instructions on creating a [Singularity][singularity] image to run [AutoDock Vina][vina] can be found below.

# Requirement

For docking the [Singularity][singularity] image should be able to consume a ligand and protein file and output a complex file as well as affinity file as shown in the example below:

```Bash
./mysingularity.img <protein file> <ligand file> <output complex file> <affinity output file>
```

