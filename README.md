# Engraved molecular models (part 4)

The collection is split across repositories because of the GitHub size limit. Other parts: [part 1](https://github.com/MolGodSci/engraved-molecular-models), [part 2](https://github.com/MolGodSci/engraved-molecular-models-2), [part 3](https://github.com/MolGodSci/engraved-molecular-models-3).
Each molecule is in exactly one part.

Free, 3D-printable ball-and-stick models of real molecules, with the **element symbol engraved on every atom**.
A student holding the model can read which atom is which and how the atoms are connected, without a colour key and even
from a single-colour print. The models are made for chemistry teachers, students and makers.

Project page: https://molgod.org/engraved-molecular-models/

## What is in this repository

```
models/<CAS>/<name>.stl          the printable mesh (binary STL, coordinates in angstrom)
models/<CAS>/<name>-render.png   a preview render of the same mesh
models/<CAS>/metadata.json       CAS number, name, formula, PubChem CID, SHA-256 of the STL, citation DOI, Commons URL
```

- Geometry comes from PubChem computed 3D conformers; atomic coordinates and connectivity are not changed.
- Each STL is byte-for-byte the same file as the one on Wikimedia Commons (the SHA-256 in `metadata.json` lets you check it).
- **Scale before printing:** STL has no unit and these files are in angstrom, so scale them (for example 10x) in your slicer.
- New molecules are added over time; this list is regenerated on every update.

## Licence

All models, renders and metadata are licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**,
see [LICENSE](LICENSE). Credit "MolGod.org", link to the original and to the licence, say what you changed, and share
adaptations under the same licence. Suggested attribution:

> "<Molecule> 3D model by MolGod.org, https://molgod.org/engraved-molecular-models/, CC BY-SA 4.0"

## How to cite

Please cite the **Zenodo concept DOI** of each molecule (column "Cite" below). It always resolves to the latest version of the
record. This repository has no DOI of its own; it is a mirror for convenient download, not a separate dataset.
`CITATION.cff` describes the collection.

Themed collections of the same models are also deposited in research repositories (B2SHARE, OSF); they are linked from the
project page above.

## Models (12)

| Molecule | CAS | Formula | Cite (Zenodo concept DOI) | Wikimedia Commons | MolGod page | PubChem CID |
|---|---|---|---|---|---|---|
| [1,2:7,8-Diepoxyoctane](models/2426-07-5/metadata.json) | 2426-07-5 | C8H14O2 | [10.5281/zenodo.24965600](https://doi.org/10.5281/zenodo.24965600) | [Commons](https://commons.wikimedia.org/wiki/File%3A1%2C27%2C8-Diepoxyoctane-3D-molecular-model-engraved-CAS-2426-07-5.stl) | [molgod.org](https://molgod.org/molecule/2426-07-5/) | [17048](https://pubchem.ncbi.nlm.nih.gov/compound/17048) |
| [2,6-Di-tert-butyl-4-methylphenol](models/128-37-0/metadata.json) | 128-37-0 | C15H24O | [10.5281/zenodo.24704495](https://doi.org/10.5281/zenodo.24704495) | [Commons](https://commons.wikimedia.org/wiki/File%3A2%2C6-Di-tert-butyl-4-methylphenol-3D-molecular-model-engraved-CAS-128-37-0.stl) | [molgod.org](https://molgod.org/molecule/128-37-0/) | [31404](https://pubchem.ncbi.nlm.nih.gov/compound/31404) |
| [2-(Cyclohexylthio)-1H-isoindole-1,3(2H)-dione](models/17796-82-6/metadata.json) | 17796-82-6 | C14H15NO2S | [10.5281/zenodo.24891593](https://doi.org/10.5281/zenodo.24891593) | [Commons](https://commons.wikimedia.org/wiki/File%3A2-%28Cyclohexylthio%29-1H-isoindole-1%2C3%282H%29-dione-3D-molecular-model-engraved-CAS-17796-82-6.stl) | [molgod.org](https://molgod.org/molecule/17796-82-6/) | [28777](https://pubchem.ncbi.nlm.nih.gov/compound/28777) |
| [2-Phenoxybenzoic acid](models/2243-42-7/metadata.json) | 2243-42-7 | C13H10O3 | [10.5281/zenodo.24965712](https://doi.org/10.5281/zenodo.24965712) | [Commons](https://commons.wikimedia.org/wiki/File%3A2-Phenoxybenzoic_acid-3D-molecular-model-engraved-CAS-2243-42-7.stl) | [molgod.org](https://molgod.org/molecule/2243-42-7/) | [75237](https://pubchem.ncbi.nlm.nih.gov/compound/75237) |
| [3,5-Bis(trifluoromethyl)phenylacetyl chloride](models/174083-39-7/metadata.json) | 174083-39-7 | C10H5ClF6O | [10.5281/zenodo.24891660](https://doi.org/10.5281/zenodo.24891660) | [Commons](https://commons.wikimedia.org/wiki/File%3A3%2C5-Bis%28trifluoromethyl%29phenylacetyl_chloride-3D-molecular-model-engraved-CAS-174083-39-7.stl) | [molgod.org](https://molgod.org/molecule/174083-39-7/) | [2779152](https://pubchem.ncbi.nlm.nih.gov/compound/2779152) |
| [3-(Diethoxyphosphoryloxy)-1,2,3-benzotriazin-4(3H)-one](models/165534-43-0/metadata.json) | 165534-43-0 | C11H14N3O5P | [10.5281/zenodo.24939045](https://doi.org/10.5281/zenodo.24939045) | [Commons](https://commons.wikimedia.org/wiki/File%3A3-%28Diethoxyphosphoryloxy%29-1%2C2%2C3-benzotriazin-4%283H%29-one-3D-molecular-model-engraved-CAS-165534-43-0.stl) | [molgod.org](https://molgod.org/molecule/165534-43-0/) | [4293995](https://pubchem.ncbi.nlm.nih.gov/compound/4293995) |
| [3-Bromo-4-chloropyridine](models/36953-42-1/metadata.json) | 36953-42-1 | C5H3BrClN | [10.5281/zenodo.24891708](https://doi.org/10.5281/zenodo.24891708) | [Commons](https://commons.wikimedia.org/wiki/File%3A3-Bromo-4-chloropyridine-3D-molecular-model-engraved-CAS-36953-42-1.stl) | [molgod.org](https://molgod.org/molecule/36953-42-1/) | [817696](https://pubchem.ncbi.nlm.nih.gov/compound/817696) |
| [4,4'-Methylenebis(2-ethyl-6-methylbenzenamine)](models/19900-72-2/metadata.json) | 19900-72-2 | C19H26N2 | [10.5281/zenodo.24939104](https://doi.org/10.5281/zenodo.24939104) | [Commons](https://commons.wikimedia.org/wiki/File%3A4%2C4%27-Methylenebis%282-ethyl-6-methylbenzenamine%29-3D-molecular-model-engraved-CAS-19900-72-2.stl) | [molgod.org](https://molgod.org/molecule/19900-72-2/) | [155611](https://pubchem.ncbi.nlm.nih.gov/compound/155611) |
| [Cyclopentane](models/287-92-3/metadata.json) | 287-92-3 | C5H10 | [10.5281/zenodo.24965690](https://doi.org/10.5281/zenodo.24965690) | [Commons](https://commons.wikimedia.org/wiki/File%3ACyclopentane-3D-molecular-model-engraved-CAS-287-92-3.stl) | [molgod.org](https://molgod.org/molecule/287-92-3/) | [9253](https://pubchem.ncbi.nlm.nih.gov/compound/9253) |
| [Glycol monoethyl ether](models/110-80-5/metadata.json) | 110-80-5 | C4H10O2 | [10.5281/zenodo.24708519](https://doi.org/10.5281/zenodo.24708519) | [Commons](https://commons.wikimedia.org/wiki/File%3AGlycol_monoethyl_ether-3D-molecular-model-engraved-CAS-110-80-5.stl) | [molgod.org](https://molgod.org/molecule/110-80-5/) | [8076](https://pubchem.ncbi.nlm.nih.gov/compound/8076) |
| [N-acetyl-D-penicillamine](models/15537-71-0/metadata.json) | 15537-71-0 | C7H13NO3S | [10.5281/zenodo.24891733](https://doi.org/10.5281/zenodo.24891733) | [Commons](https://commons.wikimedia.org/wiki/File%3AN-acetyl-D-penicillamine-3D-molecular-model-engraved-CAS-15537-71-0.stl) | [molgod.org](https://molgod.org/molecule/15537-71-0/) | [65532](https://pubchem.ncbi.nlm.nih.gov/compound/65532) |
| [Pyridine](models/110-86-1/metadata.json) | 110-86-1 | C5H5N | [10.5281/zenodo.24708614](https://doi.org/10.5281/zenodo.24708614) | [Commons](https://commons.wikimedia.org/wiki/File%3APyridine-3D-molecular-model-engraved-CAS-110-86-1.stl) | [molgod.org](https://molgod.org/molecule/110-86-1/) | [1049](https://pubchem.ncbi.nlm.nih.gov/compound/1049) |

## Source structures

Kim, S., Chen, J., Cheng, T., et al. (2025). PubChem 2025 update. *Nucleic Acids Research*, 53(D1), D1516-D1525.
https://doi.org/10.1093/nar/gkae1059

## Contact

Questions, classroom feedback and requests for a molecule by its CAS number: https://molgod.org/contact/
