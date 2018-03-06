[virtualbox]: https://www.virtualbox.org/wiki/Downloads
[vagrant]: https://www.vagrantup.com/

# WARNING THIS IS NOT WORKING YET, JUST A PROPOSED APPROACH

This is a proposed structure for generating CELPPADE Singularity containers that can be built to run on SDSC Comet, SDSC Tscc, or Tacc Stampede.

### Requirements

* [Virtualbox][virtualbox]
* [Vagrant][vagrant]
* 8gb ram or greater (preferably 16gb ram+)
* Any 64bit OS Linux, Mac OS, Windows that [Virtualbox][virtualbox] and [Vagrant][vagrant] can be installed on
* 20-50gb free disk space

### User instructions

#### 1) Download D3R source tree and unzip it

```Bash
wget https://github.com/drugdata/D3R/archive/master.zip
unzip master.zip
```

#### 2) Bring up virtual machine

```Bash
cd D3R-master/singularity/sdsc_comet
vagrant up
vagrant ssh
```

#### 3) Create Singularity image

```Bash
make singularity
```

#### 4) Test image

```Bash
./celppade.img --version
```

#### 5) Copy to /vagrant and shutdown virtual machine

```Bash
mv ./celppade.img /vagrant/.
exit
vagrant destroy
```

#### 6) Copy image to Comet