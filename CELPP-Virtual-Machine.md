[vagrant]: https://www.vagrantup.com/
[virtualbox]: https://www.virtualbox.org/wiki/VirtualBox
[git]: https://git-scm.com/
[ssh]: https://en.wikipedia.org/wiki/Secure_Shell
[centos]: https://www.centos.org/
[rdkit]: http://www.rdkit.org/
[pymol]: https://sourceforge.net/projects/pymol/
[miniconda]: https://conda.io/miniconda.html
[blast]: https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download
[vina]: http://vina.scripps.edu/
[mgltools]: http://mgltools.scripps.edu/downloads
[openeye]: https://anaconda.org/openeye/repo?type=pypi&label=main
[puppetd3r]: https://github.com/drugdata/puppet-d3r

This page describes steps to spin up a virtual machine capable of running CELPP with non-commercial software already installed. 

# Requirements

* Linux or Mac os
* [Vagrant][vagrant]
* [Virtualbox][virtualbox]
* [Git command line tools][git]
* At least 4gb ram

### Step 1 Download D3R repo

Open a terminal and issue the following commands:

```Bash
git clone https://github.com/drugdata/D3R.git
cd D3R/vagrant/centos7
```

### Step 2 Spin up virtual machine using [Vagrant][vagrant]

This step can take a while (10+ minutes)

```Bash
vagrant up
```

### Step 3 connect via [ssh][ssh] to virtual machine

```Bash
vagrant ssh
```


**What did I just do?**

With the above command **vagrant ssh** the terminal should be connected to the virtual machine that was just created. This virtual machine has the following software installed on [Centos 7][centos] using the configuration in the [Puppet-D3R repo][puppetd3r]:

* [pymol][pymol] put in /opt/pymol
* [rdkit 2016.03.3][rdkit] setup in [miniconda][miniconda] located in /opt/miniconda2
* Unlicensed [Openeye Python toolkit][openeye] under default python install
* [NCBI blast][blast] put in /usr/bin
* [AutoDock Vina][vina] in /opt/autodock_vina_1_1_2_linux_x86/bin
* [MGLTools][mgltools] in /usr/local/mgltools (Be sure to set MGL_ROOT=/usr/local/mgltools)


### Step 4 shutting down virtual machine

```Bash
# exit from virtual machine, assuming you ran step 3 command
exit
vagrant destroy
```

**NOTE:** **vagrant halt** will stop the machine, but not destroy it.

