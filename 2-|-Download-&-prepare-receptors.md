### 1 | Download & prepare receptors

| Enzyme                              | PDB  | Native ligand (for validation)   |
|-------------------------------------|------|----------------------------------|
| Cytochrome-P450 reductase           | 1AMO | NAP (phosphorylated NADPH)       |
| NAD(P)H:quinone oxidoreductase-1    | 2F1O | DTC (dicoumarol)                 |
| Apoptosis-Inducing Factor           | 3GD4 | NADH                             |

---

### 2 | Generate 3-D geometries & minimise

```bash
# convert SMILES → 3-D SDF, MMFF94 optimisation (10 000 steps)
while read id smi; do
  echo "$smi" | obabel -i smi -o sdf --gen3d -O 3d/${id}_raw.sdf
  obabel 3d/${id}_raw.sdf -O 3d/${id}_opt.sdf --minimize --steps 10000 --ff MMFF94
done < <(tail -n +2 smiles/ligands.smi)
```

### 3 | Assign formal charges, spin & partial charges

| Ligand    | Formal charge | Spin multiplicity | 
|-----------|---------------|-------------------|
| BrNQ      | 0             | 1 (singlet)       | 
| BrNQH•–   | –1            | 2 (doublet)       | 
| BrNQH₂    | 0             | 1                 |
| BrNQ-SG   | –1*           | 1                 | 
| GSH       | –1†           | 1                 | 

<sup>*</sup> Deprotonated C-2 sulfonium yields the –1 charge seen in the mass spectrum (m/z 462 = [M–H]⁻).  
<sup>†</sup> GSH exists mainly as the singly deprotonated thiolate at physiological pH.  
 
```bash
# neutral parent quinone (singlet)
obabel 3d/BrNQ_opt.sdf   -O pdbqt/BrNQ.pdbqt \
       --partialcharge gasteiger --addhydrogens

# semiquinone radical (doublet, –1)
obabel 3d/BrNQH_rad_opt.sdf -O pdbqt/BrNQH_rad.pdbqt \
       --partialcharge gasteiger --mult 2 --charge -1 --addhydrogens

# fully reduced hydroquinone (singlet)
obabel 3d/BrNQH2_opt.sdf -O pdbqt/BrNQH2.pdbqt \
       --partialcharge gasteiger --addhydrogens

# BrNQ–GSH conjugate (also net –1)
obabel 3d/BrNQ_SG_opt.sdf -O pdbqt/BrNQ_SG.pdbqt \
       --partialcharge gasteiger --addhydrogens --charge -1

# GSH conjugate (net –1 at pH 7.4)
obabel 3d/GSH_opt.sdf    -O pdbqt/GSH.pdbqt \
       --partialcharge gasteiger --addhydrogens --charge -1
```
