# Dark matter and galaxy cross-correlations with the Cherenkov Telescope Array Observatory
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17704724.svg)](https://doi.org/10.5281/zenodo.17704724)

This repository contains the data associated with the paper [**arXiv:2505.20383**](https://arxiv.org/abs/2505.20383).

**Authors:** Elena Pinetti, Veronika Vodeb, Aurelio Amerio, Alessandro Cuoco, Stefano Camera, Nicolao Fornengo, Gabrijela Zaharijas.

## Abstract

The Cherenkov Telescope Array Observatory (CTAO) will be a ground-based Cherenkov telescope performing wide-sky surveys, ideal for anisotropy studies such as cross-correlations with tracers of the cosmic large-scale structure. Cross-correlations can shed light on high-energy γ-ray sources and potentially reveal exotic signals from particle dark matter. In this work, we investigate CTAO sensitivity to cross-correlation signals between γ-ray emission and galaxy distributions. We find that by using dense, low-redshift catalogs like 2MASS, and for integration times around 50 hours, this technique achieves sensitivities to both annihilating and decaying dark matter signals that are competitive with those from dwarf galaxy and cluster analyses.

## Repository Contents

This repository contains CSV files providing the sensitivity limits derived in the paper for an integration time of 50 hours. The data covers both Dark Matter annihilation and decay scenarios across various standard model channels ($b\bar{b}$, $e^+e^-$, $\tau^+\tau^-$, $W^+W^-$).

### Data Format

**Annihilation Files (`ann_\*.csv`)**

- **Columns:** `mDM` [GeV], `<σv>` [cm³/s]
- **Description:** Dark Matter mass vs. thermally averaged cross-section.

**Decay Files (`dec_\*.csv`)**

- **Columns:** `mDM` [GeV], `τ` [s]
- **Description:** Dark Matter mass vs. decay lifetime.

### File List

**Annihilating Dark Matter:**

- `ann_bb_50h.csv`
- `ann_ee_50h.csv`
- `ann_tautau_50h.csv`
- `ann_ww_50h.csv`

**Decaying Dark Matter:**

- `dec_bb_50h.csv`
- `dec_ee_50h.csv`
- `dec_tautau_50h.csv`
- `dec_WW_50h.csv`

## Citation

If you use this data in your work, please cite the following:

```
@article{Pinetti:2025hgd,
    author = "Pinetti, Elena and Vodeb, Veronika and Amerio, Aurelio and Cuoco, Alessandro and Camera, Stefano and Fornengo, Nicolao and Zaharijas, Gabrijela",
    title = "{Across the Universe: Dark Matter and Galaxy Cross-Correlations with the Cherenkov Telescope Array Observatory}",
    eprint = "2505.20383",
    archivePrefix = "arXiv",
    primaryClass = "astro-ph.HE",
    month = "5",
    year = "2025"
}
```