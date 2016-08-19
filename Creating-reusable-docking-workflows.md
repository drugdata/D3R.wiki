[singularity]: http://singularity.lbl.gov/
[vina]: http://vina.scripps.edu/
[celpp]: https://drugdesigndata.org/about/celpp


This page defines a convention for using [Singularity][singularity] (http://singularity.lbl.gov/) to create portable docking workflows.

[Singularity][singularity] lets the workflow developer create an environment to run their application with all needed dependencies.  


# Requirement

For docking the [Singularity][singularity] image should be able to consume a ligand and protein file and output a complex file as well as affinity file as shown in the example below:

```Bash
./mysingularity.img <protein file> <ligand file> <output complex file> <affinity output file>
```

# Example docking workflow 

This section provides instructions on how to create an example [Singularity][singularity] image to run [AutoDock Vina][vina] from a [CELPP][celpp] prepared structure.
