[pdbid]: http://www.rcsb.org/pdb/staticHelp.do?p=help/advancedsearch/pdbIDs.html
[inchi]: https://en.wikipedia.org/wiki/International_Chemical_Identifier
[mcss]: http://strcomp.protein.osaka-u.ac.jp/kcombu/doc/README_mcs.html
[pdb]: https://en.wikipedia.org/wiki/Protein_Data_Bank
[3d]: http://proteopedia.org/wiki/index.php/Atomic_coordinate_file

This page contains a dictionary of commonly used terms

### hiResApo

Highest resolution unbound **Candidate** protein.

### Candidate

  A protein with [3D coordinates][3d] and similar sequence to the **Target** that can be used for pose prediction.

### Candidate ligand

  A ligand co-crystallized in the **Candidate** protein with known [3D coordinates][3d].

### Hit

  A term internal to **BlastNFilter** that refers to a potential **Candidate** protein.

### hiResHolo

  Highest resolution ligand-bound **Candidate** protein.

### hiTanimoto

  The Candidate protein that contains the ligand with highest fingerprint Tanimoto similarity to the Target ligand.

### LMCSS

  The **Candidate** protein that contains the ligand with the largest maximum common substructure ([MCSS][mcss]) to the **Target** ligand.

### Ligand

  Small molecule that binds to the **Target** or **Candidate** protein.

### MaxMCSS

  See **LMCSS** for definition.

### Stage
 
  A set of tasks that can be run in parallel. Stages are identified numerically (1,2,3...) and the number denotes the order they are invoked.

### Task

  A set of processing steps. Tasks are identified by a label (dataimport, blastnfilter, glide...)

### SMCSS

  The **Candidate** protein that contains the ligand with the smallest maximum common substructure ([MCSS][mcss]) to the **Target** ligand.

### Target

The protein which has primary sequence released, but not the [3D coordinates][3d].    

### Target ligand

The ligand linked with the **Target** protein which has [Inchi][inchi] format released.

### Candidate Selection Criteria (CSC this name is not set in stone yet and could change)

A set of criteria used to select **Candidates** The ones used by CELPP are **_LMCSS, SMCSS, hiResApo, hiResHolo, hiTanimoto_**
