* [Conda environment setup](https://github.com/SantosRAC/analysis_sorghum_paired_rnaseq_microbiome/wiki/Transcriptomic-analyses)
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

conda config --prepend channels conda-forge
conda config --prepend channels bioconda

# now create the Py2 env with MGLTools
conda create -n adt_py2 python=2.7 mgltools

