<h3 data-start="1059" data-end="1106" class="">2 | Download &amp; prepare receptors </h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
Enzyme | PDB | Native ligand (for validation)
-- | -- | --
Cytochrome-P450 reductase | 1AMO | NAP (phosphorylated NADPH)
NAD(P)H:quinone oxidoreductase-1 | 2F1O | DTC (dicoumarol)
Apoptosis-Inducing Factor | 3GD4 | NADH

</div></div>

2 Generate 3-D geometries & minimise
bash
Copiar
Editar
# ➊ convert SMILES → 3-D SDF, ➋ MMFF94 optimisation (10 000 steps)
while read id smi; do
  echo "$smi" | obabel -i smi -o sdf --gen3d -O 3d/${id}_raw.sdf
  obabel 3d/${id}_raw.sdf -O 3d/${id}_opt.sdf --minimize --steps 10000 --ff MMFF94
done < <(tail -n +2 smiles/ligands.smi)