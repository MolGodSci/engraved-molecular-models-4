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

## Models (2)

| Molecule | CAS | Formula | Cite (Zenodo concept DOI) | Wikimedia Commons | MolGod page | PubChem CID |
|---|---|---|---|---|---|---|
| [Glycol monoethyl ether](models/110-80-5/metadata.json) | 110-80-5 | C4H10O2 | [10.5281/zenodo.24708519](https://doi.org/10.5281/zenodo.24708519) | [Commons](https://commons.wikimedia.org/wiki/File%3AGlycol_monoethyl_ether-3D-molecular-model-engraved-CAS-110-80-5.stl) | [molgod.org](https://molgod.org/molecule/110-80-5/) | [8076](https://pubchem.ncbi.nlm.nih.gov/compound/8076) |
| [Pyridine](models/110-86-1/metadata.json) | 110-86-1 | C5H5N | [10.5281/zenodo.24708614](https://doi.org/10.5281/zenodo.24708614) | [Commons](https://commons.wikimedia.org/wiki/File%3APyridine-3D-molecular-model-engraved-CAS-110-86-1.stl) | [molgod.org](https://molgod.org/molecule/110-86-1/) | [1049](https://pubchem.ncbi.nlm.nih.gov/compound/1049) |

## Source structures

Kim, S., Chen, J., Cheng, T., et al. (2025). PubChem 2025 update. *Nucleic Acids Research*, 53(D1), D1516-D1525.
https://doi.org/10.1093/nar/gkae1059

## Contact

Questions, classroom feedback and requests for a molecule by its CAS number: https://molgod.org/contact/
