This page attempts to roughly document how the data structures between D3R Grand Challenge and CELPP differ.

### First an example

Below the target (ligand with no known structure) **5lqj** is to be docked into **4p7k**

A **target** in CELPP:

```Bash
<target id>/
        LMCSS-<target id>_<candidate id>_docked.pdb
        LMCSS-<target id>_<candidate id>_docked.mol
```

```Bash
5lqj/
     LMCSS-5lqj_2eb2_docked.pdb
     LMCSS-5lqj_2eb2_docked.mol
```

A **target** in D3R Grand Challenge:

```Bash
<pdb id of molecule to dock into>-<target id>-1.pdb
<pdb id of molecule to dock into>-<target id>-1.mol
```

```Bash
4p7k-5lqj_hsp90-1.pdb
4p7k-5lqj_hsp90-1.mol
```

