we created the enviroment using the following commands:
conda create -n docking \
  -c conda-forge \
  python=3.11 openbabel pdb-tools \
  -y

also, the initial setup of the workdir is the following:
BrNQ_docking/
├─ 01_raw/                # PDB & ligand originals
├─ 02_prep/               # cleaned receptors & ligands
├─ 03_validation/         # redocking logs & poses
├─ 04_docking/            # production runs
└─ 99_reports/            # tables, figures, scripts