environment.yaml
name: quinone_docking
channels: [conda-forge, bioconda, defaults]
dependencies:
  - python=3.11
  - openbabel
  - mgltools      # AutoDockTools scripts
  - autodock-vina
  - pdb-tools
  - plip

conda activate quinone_docking  
