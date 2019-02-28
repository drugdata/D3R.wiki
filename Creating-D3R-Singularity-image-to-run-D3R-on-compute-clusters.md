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
[vagrant]: https://www.vagrantup.com/
[virtualbox]: https://www.virtualbox.org/wiki/VirtualBox
[ssh]: https://en.wikipedia.org/wiki/Secure_Shell


This page describes steps to follow to create a D3R [Singularity][singularity] image that allows one to run **CELPP** on any environment with [Singularity][singularity]. Please note you still need to have valid licenses for the commercial software tools used by **CELPP** ([Schrodinger][schrodinger] & [OpenEye][openeye]).

To make the image creation as painless as possible a [Vagrant][vagrant] virtual machine is used that has all base software including [Singularity][singularity] that is needed to build the image.

## Requirements

* Linux or Mac os
* [Vagrant][vagrant]
* [Virtualbox][virtualbox]
* [Git command line tools][git]
* At least 4gb ram
* 6-10 gigabytes of free disk space (The image file created will be 4 gigabytes)

## Step 1 Check out code

```Bash
git clone https://github.com/drugdata/D3R.git
cd D3R/singularity
```

**Note:** If you don't have [Git][git] you can always just go to https://github.com/drugdata/D3R and download a [zip][zip] file of the repository and uncompress the [zip][zip] file.

## Step 2 Spin up virtual machine using [Vagrant][vagrant]

```Bash
vagrant up
```

### Step 3 connect via [ssh][ssh] to virtual machine

```Bash
vagrant ssh
```

## Step 4 Build [Singularity][singularity] image


The command below builds the D3R [Singularity][singularity] image storing it in **build/d3r.img**

```Bash
cd /vagrant
make singularity
```

## Step 3 Test run

Run this command
```Bash
/home/vagrant/build/d3r.img --version
```
and you should see output like so (the version might be different)

```Bash
celpprunner.py 1.10.0
```
After copying the image, logout of vagrant and shut down the vagrant machine
```Bash
vagrant suspend
```
