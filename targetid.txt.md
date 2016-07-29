[pdbid]: http://www.rcsb.org/pdb/staticHelp.do?p=help/advancedsearch/pdbIDs.html
[inchi]: https://en.wikipedia.org/wiki/International_Chemical_Identifier
[mcss]: http://strcomp.protein.osaka-u.ac.jp/kcombu/doc/README_mcs.html
[pdb]: https://en.wikipedia.org/wiki/Protein_Data_Bank

**\<target id\>.txt** contains the following information about the [PDBID][pdbid]


**Format:**

* **ph** -- The crystalazation pH. Used to prepare structures for docking.

* **ligand** -- The [PDB][pdb] resname of the query ligand

* **inchi** -- The [inchi][inchi] string of the query ligand

* **LMCSS** -- The [PDBID][pdbid] of the hit that contains the ligand with the largest maximum common substructure ([MCSS][mcss]) to the query ligand

* **SMCSS** -- The [PDBID][pdbid] of the hit that contains the ligand with the smallest [MCSS][mcss] to the query ligand

* **hiResHolo** -- The [PDBID][pdbid] of the highest resolution holo, or ligand bound, blast hit.

* **hiResApo** -- The [PDBID][pdbid] of the highest resolution apo, or unbound, blast hit.


**Example 4za4.txt:**

```Bash
query, 4za4
ph, 7.4
ligand, 4LU
inchi, InChI=1S/C22H29N4O9P/c1-10-7-12-16-15(11(10)2)22(3,4)5-6-25(16)17-19(23-21(31)24-20(17)30)26(12)8-13(27)18(29)14(28)9-35-36(32,33)34/h6-7,13-14,18,27-29H,5,8-9H2,1-4H3,(H3-,23,24,30,31,32,33,34)/p+1/t13-,14+,18-/m0/s1
LMCSS, 4zz3, 4PP
SMCSS, 3ax3, 4LP
hiResHolo, 2ax1, XDN
hiResApo, 2ll3, GSS
```