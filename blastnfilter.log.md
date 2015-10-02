Output from **blastnfilter.py** program.

**Example**

```Bash
Query ID: 4p7p|Sequence count: 1|Dock count: 0
Status: Discarded
Reason: No dockable ligands bound
Chain_1: Length = 325

Query ID: 4d0j|Sequence count: 1|Dock count: 3
Status: Discarded
Reason: The number of dockable ligands is above the threshold
Chain_1: Length = 857
Ligand: MAN
Ligand: NAG
Ligand: BGC

Query ID: 3x2q|Sequence count: 13|Dock count: 1
Status: Discarded
Reason: The number of unique sequences is above the threshold
Reason: Contains other than protein sequences
Chain_1: Length = 518
Chain_2: Length = 231
Chain_3: Length = 261
Chain_4: Length = 147
Chain_5: Length = 109
Chain_6: Length = 98
Chain_7: Length = 89
Chain_8: Length = 85
Chain_9: Length = 77
Chain_10: Length = 59
Chain_11: Length = 56
Chain_12: Length = 47
Chain_13: Length = 46
Ligand: CHD

Query ID: 3wz5|Sequence count: 1|Dock count: 0
Status: Discarded
Reason: No dockable ligands bound
Reason: Contains other than protein sequences
Chain_1: Length = 156

Query ID: 3wz4|Sequence count: 1|Dock count: 0
Status: Discarded
Reason: No dockable ligands bound
Reason: Contains other than protein sequences
Chain_1: Length = 156

Query ID: 3wz3|Sequence count: 1|Dock count: 0
Status: Discarded
Reason: No dockable ligands bound
Reason: Contains other than protein sequences
Chain_1: Length = 172

Query ID: 3wy4|Sequence count: 1|Dock count: 0
Status: Discarded
Reason: No dockable ligands bound
Chain_1: Length = 538

Query ID: 4za4|Sequence count: 1|Dock count: 1
Chain_1: Length = 508
Ligand: 4LU

  Hit ID: 4zab|Sequence count: 1|Chain count: 1|Dock count: 3
  Status: Elected for docking
  Reason: The BLAST hit is bound to the ligand with the largest maximum common substructure
  Chain_A_1:  Length = 508|%identity = 1.0 (with Chain_1)|%coverage = 1.0 (with Chain_1)
  Ligand: 4LU|MCSS size: 39 (with 4LU)
  Ligand: FZZ|MCSS size: 39 (with 4LU)
  Ligand: 4LW
  Method: x-ray diffraction|Resolution: 1.16

  Hit ID: 4zaa|Sequence count: 1|Chain count: 1|Dock count: 3
  Status: Elected for docking
  Reason: The BLAST hit is bound to the ligand with the largest maximum common substructure
  Reason: The BLAST hit is bound to the ligand with the smallest maximum common substructure
  Chain_A_1:  Length = 508|%identity = 1.0 (with Chain_1)|%coverage = 1.0 (with Chain_1)
  Ligand: 4LU|MCSS size: 39 (with 4LU)
  Ligand: FZZ|MCSS size: 39 (with 4LU)
  Ligand: 4M4|MCSS size: 7 (with 4LU)
  Method: x-ray diffraction|Resolution: 1.24

  Hit ID: 4za9|Sequence count: 1|Chain count: 1|Dock count: 1
  Status: Elected for docking
  Reason: The BLAST hit is the highest resolution holo structure
  Reason: The BLAST hit is bound to the ligand with the largest maximum common substructure
  Chain_A_1:  Length = 508|%identity = 1.0 (with Chain_1)|%coverage = 1.0 (with Chain_1)
  Ligand: 4MJ|MCSS size: 39 (with 4LU)
  Method: x-ray diffraction|Resolution: 1.01

  Hit ID: 4za8|Sequence count: 1|Chain count: 1|Dock count: 3
  Status: Elected for docking
  Reason: The BLAST hit is bound to the ligand with the largest maximum common substructure
  Chain_A_1:  Length = 508|%identity = 1.0 (with Chain_1)|%coverage = 1.0 (with Chain_1)
  Ligand: 4LU|MCSS size: 39 (with 4LU)
  Ligand: FZZ|MCSS size: 39 (with 4LU)
  Ligand: F5C
  Method: x-ray diffraction|Resolution: 1.06
```