[singularity]: http://singularity.lbl.gov/
[vina]: http://vina.scripps.edu/
[celpp]: https://drugdesigndata.org/about/celpp
[definitionfile]: https://github.com/drugdata/D3R/wiki/singularityexample/example.def
[runscript]: https://github.com/drugdata/D3R/wiki/singularityexample/runscript.sh
[video]: https://www.youtube.com/watch?v=xuIQoth0r4E


This page defines a convention for using [Singularity][singularity] (http://singularity.lbl.gov/) to create portable docking workflows.

[Singularity][singularity] lets the workflow developer create an environment to run their application with all needed dependencies.  

A good video on [Singularity][singularity] can be found on their website or here:

**https://www.youtube.com/watch?v=xuIQoth0r4E**


## Requirement

The only requirement is a default run script should be setup on the [Singularity][singularity] image (ie put script in **/singularity** file on image) that will run the docking and runs with the following command line:

**\<protein file\> \<ligand file\> \<output complex file\> \<affinity output file\>**

**Example:**
```Bash
./mysingularity.img 1fcz.pdb 12345.lig output.complex foo.affinity.out
```

## Example docking workflow 

This section provides instructions on how to create an example [Singularity][singularity] image with default run script.

**Requires:** Working installation of [Singularity][singularity], wget, and sudo access

### Create Singularity image

Below are a set of commands that create a singularity using a [downloaded definition file][definitionfile] and [runscript][runscript].  In theory one should be able to just run the commands below and end up with a [Singularity][singularity] image file named **example.img** that will run the [runscript][runscript] when executed (./example.img)
  
```Bash
# create a temporary directory named foo
mkdir foo
cd foo

# create singularity image
sudo singularity create -s 1024 example.img

# download def file
wget https://github.com/drugdata/D3R/wiki/singularityexample/example.def

# download run script
wget https://github.com/drugdata/D3R/wiki/singularityexample/runscript.sh

# bootstrap with centos 7
sudo singularity bootstrap example.img example.def

# try it out
./example.img

```


If all is good output from running **./example.img** should look like this:

```Bash

Put docking logic here in /singularity file on image

This script should expect this will be passed on command line:

<protein file> <ligand file> <output complex file> <affinity output file>

```