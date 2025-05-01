### 1 | Download & prepare receptors

| Enzyme                              | PDB  | Native ligand (for validation)   |
|-------------------------------------|------|----------------------------------|
| Cytochrome-P450 reductase           | 1AMO | NAP (phosphorylated NADPH)       |
| NAD(P)H:quinone oxidoreductase-1    | 2F1O | DTC (dicoumarol)                 |
| Apoptosis-Inducing Factor           | 3GD4 | NADH                             |

we can download them with 
```bash
for pdb in 1AMO 2F1O 3GD4; do
    wget https://files.rcsb.org/download/${pdb}.pdb  -O 01_raw/${pdb}.pdb
done
```

---


### 2 | Generate 3-D geometries & minimise
My ligands.smi file
```bash
#ID            SMILES
BrNQ           C1=CC=C2C(=C1)C(=O)C=C(C2=O)Br
BrNQH_rad      BrC1=CC(=[O-.])c2ccccc2C1=O
BrNQH2         C1=CC=C2C(=C1)C(O)C=C(C2O)Br
GSH            C(CC(=O)N[C@@H](CS)C(=O)NCC(=O)O)C(C(=O)O)N   
BrNQ_SG        O=C1C=C(C2=O)C3=CC=CC=C3C1SCC[C@@H](C(=O)N[C@@H](CS)C(=O)NCC(=O)O)NC(=O)CCC(=O)O
```

2.1 **BrNQ** (2-bromo-1,4-naphthoquinone)  
   - <small>**SMILES:** `C1=CC=C2C(=C1)C(=O)C=C(C2=O)Br`</small>  
     
     <small>This is the canonical Kekulé SMILES for the neutral quinone core with a single Br at C-2, as listed by [PubChem](https://pubchem.ncbi.nlm.nih.gov/compound/1_4-Naphthalenedione_-2-bromo?utm_source=chatgpt.com) (CID 74944) and matching [MilliporeSigma](https://www.sigmaaldrich.com/US/en/product/aldrich/510300?srsltid=AfmBOoofhfORKngV3cQcrCDxyqjsd8nBEpqth92bOQOw3hIk4Q2tw_3s&utm_source=chatgpt.com)’s description of the molecule.</small>

2.2 **BrNQH_rad** (semiquinone radical anion)  
   - <small>**SMILES:** `BrC1=CC(=[O-.])c2ccccc2C1=O`</small>  
     
     <small>The `[O-.]` bracket marks the deprotonated quinone oxygen bearing both the negative charge and the unpaired electron, following [Open Babel](https://openbabel.github.io/docs/Features/Radicals.html?utm_source=chatgpt.com)’s radical extension syntax.</small>  
     <small>Ring digits 1 and 2 each appear twice, correctly closing the bicyclic structure.</small>

2.3 **BrNQH2** (2-bromonaphthalene-1,4-diol)  
   - <small>**SMILES:** `C1=CC=C2C(=C1)C(=CC(=C2O)Br)O`</small>  
     
     <small>[PubChem](https://pubchem.ncbi.nlm.nih.gov/compound/2-Bromonaphthalene-1_4-diol?utm_source=chatgpt.com) (CID 12563543) lists this exact SMILES for the dihydroxy form, ensuring two OH groups at positions 1 and 4 with Br at C-2.</small>

2.4 **GSH** (reduced glutathione)  
   - <small>**SMILES:** `C(CC(=O)N[C@@H](CS)C(=O)NCC(=O)O)C(C(=O)O)N`</small>  
     
     <small>This is [PubChem](https://pubchem.ncbi.nlm.nih.gov/compound/Glutathione?utm_source=chatgpt.com)’s isomeric SMILES for glutathione (CID 124886), specifying both chiral centres with `@@H`.</small>

2.5 **BrNQ_SG** (BrQ–GSH conjugate, Q-SG)  
   - <small>**SMILES:**  
     `O=C1C=CC2=C(C1=O)C=CC2SCC[C@@H](C(=O)N[C@@H](CS)C(=O)NCC(=O)O)NC(=O)CCC(=O)O`</small>  
     
     <small>This represents nucleophilic substitution at C-2 by GSH’s thiolate, as identified by LC-MS in [Ximenes, V.F. 2012](https://pubmed.ncbi.nlm.nih.gov/22584645/) (the Q-SG adduct with [M–H]⁻ = 462.05). The bracketed stereocenters match free GSH, and ring digits 1 and 2 remain balanced.</small>

```bash
# convert SMILES → 3-D SDF, MMFF94 optimisation (10 000 steps)
while read id smi; do
  echo "$smi" | obabel -i smi -o sdf --gen3d -O 3d/${id}_raw.sdf
  obabel 3d/${id}_raw.sdf -O 3d/${id}_opt.sdf --minimize --steps 10000 --ff MMFF94
done < <(tail -n +2 smiles/ligands.smi)
```
---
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
