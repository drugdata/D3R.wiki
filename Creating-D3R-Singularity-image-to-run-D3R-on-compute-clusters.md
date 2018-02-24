[singularity]: http://singularity.lbl.gov/
[schrodinger]: https://www.schrodinger.com/
[openeye]: https://www.eyesopen.com/
[sudo]: https://www.sudo.ws/
[make]: https://www.gnu.org/software/make/
[zip]: https://en.wikipedia.org/wiki/Zip_(file_format)
[git]: https://git-scm.com/
[centos]: https://www.centos.org/
[pypi]: https://pypi.python.org/pypi
[pip]: https://pypi.python.org/pypi/pip

This page describes steps to follow to create a D3R [Singularity][singularity] image that allows one to run **CELPP** on any environment with [Singularity][singularity]. Please note you still need to have valid licenses for the commercial software tools used by **CELPP** ([Schrodinger][schrodinger] & [OpenEye][openeye]).

**NOTE:** At the time of this writing these instructions used version of D3R from **chrisdev** branch. Be sure to check this branch out when following the instructions below.

## Requirements

* Linux distribution ([Centos 7][centos] is what we tested on)
* [Singularity 2.2.1+][singularity]
* Must be able to [sudo][sudo] to **root** user
* [Make][make]
* 6-10 gigabytes of free disk space (The image file created will be 4 gigabytes)

## Step 1 Check out code

```Bash
git clone -b chrisdev https://github.com/drugdata/D3R.git
cd D3R/singularity
```

**Note:** If you don't have [Git][git] you can always just go to https://github.com/drugdata/D3R and download a [zip][zip] file of the repository and uncompress the [zip][zip] file.


## Step 2 Build [Singularity][singularity] image

**Note:** The command below assumes you ran **cd D3R/singularity** in **Step 1**

The command below builds the D3R [Singularity][singularity] image storing it in **build/d3r.img**

```Bash
make singularity
```

**Tip:** The above command will download D3R from [pypi][pypi] using [pip][pip]. To use an alternate version of **D3R** source code just build a d3r wheel file (ie d3r-1.9.0rc0-py2.py3-none-any.whl) and copy it **D3R/singularity** directory. The build system will see this file and use it instead. **WARNING** only put one **d3r...whl** file in directory otherwise code will randomly pick one.

## Step 3 Test run

Run this command
```Bash
build/d3r.img --version
```
and you should see output like so (the version might be different)

```Bash
celpprunner.py 1.9.0rc
```

