[virtualbox]: https://www.virtualbox.org/wiki/Downloads
[vagrant]: https://www.vagrantup.com/

# WARNING THIS IS NOT WORKING YET, JUST A PROPOSED APPROACH

This is a proposed structure for generating CELPPADE Singularity containers that can be built to run on SDSC Comet, SDSC Tscc, or Tacc Stampede.

Basically the steps below have the user launch a virtual machine with Singularity installed. The user can then create the Singularity image and tweak it to their needs (by editing definition file we give them). When they are happy they copy it to Comet for invocation. 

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

#### 4) Edit definition file to install own software

User edits a file like this one:
```Bash
# Copyright (c) 2015-2016, Gregory M. Kurtzer. All rights reserved.
# 
# "Singularity" Copyright (c) 2016, The Regents of the University of California,
# through Lawrence Berkeley National Laboratory (subject to receipt of any
# required approvals from the U.S. Dept. of Energy).  All rights reserved.


BootStrap: yum
OSVersion: 7
MirrorURL: http://mirror.centos.org/centos-%{OSVERSION}/%{OSVERSION}/os/$basearch/
Include: yum

# If you want the updates (available at the bootstrap date) to be installed
# inside the container during the bootstrap instead of the General Availability
# point release (7.x) then uncomment the following line
#UpdateURL: http://mirror.centos.org/centos-%{OSVERSION}/%{OSVERSION}/updates/$basearch/

%setup
    cp runscript.sh "$SINGULARITY_ROOTFS/singularity"
    chmod a+rx "$SINGULARITY_ROOTFS/singularity"
%post
    echo "Hello from inside the container"
    yum -y install vim-minimal make git wget pciutils
    rpm -Uvh https://yum.puppetlabs.com/puppetlabs-release-pc1-el-7.noarch.rpm
    yum -y install puppet-agent
    mkdir -p /oasis /projects /data /state/partition1 /scratch /scratch1 /scratch2 /ccdbprod
    
    echo "Cloning puppet-d3r"
    git clone -b chrisdev https://github.com/drugdata/puppet-d3r.git d3r
    echo -e "\n# Run the d3r open class\nclass { 'd3r::open': }\n" >> /d3r/manifests/open.pp

    echo "Running puppet apply"
    /opt/puppetlabs/bin/puppet apply /d3r/manifests/open.pp
    rm /Miniconda2-latest-Linux-x86_64.sh 
    rm /pymol-v1.8.4.0.tar.bz2
%test
    /singularity --version

```

#### 5) Test image

```Bash
./celppade.img --version
```

#### 6) Copy to /vagrant and shutdown virtual machine

```Bash
mv ./celppade.img /vagrant/.
exit
vagrant destroy
```

#### 7) Copy image to Comet