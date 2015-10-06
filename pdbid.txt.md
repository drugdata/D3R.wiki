[pdbid]: http://www.rcsb.org/pdb/staticHelp.do?p=help/advancedsearch/pdbIDs.html
[inchi]: https://en.wikipedia.org/wiki/International_Chemical_Identifier
[mcss]: http://strcomp.protein.osaka-u.ac.jp/kcombu/doc/README_mcs.html
[pdb]: https://en.wikipedia.org/wiki/Protein_Data_Bank

**\<PDBID\>.txt** contains the following information about the [PDBID][pdbid]


**Format:**

* **ph** -- The crystalazation pH. Used to prepare structures for docking.

* **ligand** -- The [PDB][pdb] resname of the query ligand

* **inchi** -- The [inchi][inchi] string of the query ligand

* **largest** -- The [PDBID][pdbid] of the hit that contains the ligand with the largest maximum common substructure ([MCSS][mcss]) to the query ligand

* **smallest** -- The [PDBID][pdbid] of the hit that contains the ligand with the smallest [MCSS][mcss] to the query ligand

* **holo** -- The [PDBID][pdbid] of the highest resolution holo, or ligand bound, blast hit.

* **apo** -- The [PDBID][pdbid] of the highest resolution apo, or unbound, blast hit.


**Example 4za4.txt:**

```Bash
query, 4za4
ph, 7.4
ligand, 4LU
inchi, InChI=1S/C22H29N4O9P/c1-10-7-12-16-15(11(10)2)22(3,4)5-6-25(16)17-19(23-21(31)24-20(17)30)26(12)8-13(27)18(29)14(28)9-35-36(32,33)34/h6-7,13-14,18,27-29H,5,8-9H2,1-4H3,(H3-,23,24,30,31,32,33,34)/p+1/t13-,14+,18-/m0/s1
largest, 4zz3, 4PP
smallest, 3ax3, 4LP
holo, 2ax1, XDN
apo, 2ll3, GSS
```

**Alternate Example 5c1w.txt (this is what blastnfilter.py is kicking out now, not sure what format is right)**

```Bash
Query ID: 5c1w|Sequence count: 1|Dock count: 1
Chain_1: Length = 362
Ligand: 4XS

  Hit ID: 5c1w|Sequence count: 1|Chain count: 2|Dock count: 1
  Status: Elected for docking
  Reason: The BLAST hit is bound to the ligand with the largest maximum common substructure
  Chain_B_1:  Length = 362|%identity = 1.0 (with Chain_1)|%coverage = 1.0 (with Chain_1)
  Chain_A_1:  Length = 362|%identity = 1.0 (with Chain_1)|%coverage = 1.0 (with Chain_1)
  Ligand: 4XS|MCSS size: 12 (with 4XS)
  Method: x-ray diffraction|Resolution: 1.7

  Hit ID: 4msh|Sequence count: 1|Chain count: 2|Dock count: 1
  Status: Elected for docking
  Reason: The BLAST hit is bound to the ligand with the smallest maximum common substructure
  Chain_B_1:  Length = 345|%identity = 0.99 (with Chain_1)|%coverage = 0.95 (with Chain_1)
  Chain_A_1:  Length = 345|%identity = 0.99 (with Chain_1)|%coverage = 0.95 (with Chain_1)
  Ligand: 2D0|MCSS size: 4 (with 4XS)
  Method: x-ray diffraction|Resolution: 2.3

  Hit ID: 4lm3|Sequence count: 1|Chain count: 2|Dock count: 1
  Status: Elected for docking
  Reason: The BLAST hit is bound to the ligand with the smallest maximum common substructure
  Chain_B_1:  Length = 345|%identity = 0.99 (with Chain_1)|%coverage = 0.95 (with Chain_1)
  Chain_A_1:  Length = 345|%identity = 0.99 (with Chain_1)|%coverage = 0.95 (with Chain_1)
  Ligand: 9ZE|MCSS size: 4 (with 4XS)
  Method: x-ray diffraction|Resolution: 1.49

  Hit ID: 4lm2|Sequence count: 1|Chain count: 2|Dock count: 1
  Status: Elected for docking
  Reason: The BLAST hit is bound to the ligand with the smallest maximum common substructure
  Chain_B_1:  Length = 345|%identity = 0.99 (with Chain_1)|%coverage = 0.95 (with Chain_1)
  Chain_A_1:  Length = 345|%identity = 0.99 (with Chain_1)|%coverage = 0.95 (with Chain_1)
  Ligand: 8ZE|MCSS size: 4 (with 4XS)
  Method: x-ray diffraction|Resolution: 1.55

  Hit ID: 4llp|Sequence count: 1|Chain count: 2|Dock count: 1
  Status: Elected for docking
  Reason: The BLAST hit is bound to the ligand with the smallest maximum common substructure
  Chain_B_1:  Length = 345|%identity = 0.99 (with Chain_1)|%coverage = 0.95 (with Chain_1)
  Chain_A_1:  Length = 345|%identity = 0.99 (with Chain_1)|%coverage = 0.95 (with Chain_1)
  Ligand: 4ZE|MCSS size: 4 (with 4XS)
  Method: x-ray diffraction|Resolution: 1.75

  Hit ID: 2ous|Sequence count: 1|Chain count: 2|Dock count: 0
  Status: Elected for docking
  Reason: The BLAST hit is the highest resolution apo structure
  Chain_B_1:  Length = 331|%identity = 1.0 (with Chain_1)|%coverage = 0.91 (with Chain_1)
  Chain_A_1:  Length = 331|%identity = 1.0 (with Chain_1)|%coverage = 0.91 (with Chain_1)
  Method: x-ray diffraction|Resolution: 1.45
```