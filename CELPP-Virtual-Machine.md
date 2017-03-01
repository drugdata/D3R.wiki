[vagrant]: https://www.vagrantup.com/
[virtualbox]: https://www.virtualbox.org/wiki/VirtualBox
[git]: https://git-scm.com/
[ssh]: https://en.wikipedia.org/wiki/Secure_Shell

This page describes steps to spin up a virtual machine capable of running CELPP with non-commercial software already installed. 

# Requirements

* Linux or Mac os
* [Vagrant][vagrant]
* [Virtualbox][virtualbox]
* [Git command line tools][git]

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

### Step 4 shutting down virtual machine

```Bash
# exit from virtual machine, assuming you ran step 3 command
exit
vagrant destroy
```

**NOTE:** **vagrant halt** will stop the machine, but not destroy it.

