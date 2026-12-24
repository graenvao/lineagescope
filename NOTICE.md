# Notice — layered licenses

- Code and documentation: MIT License, Copyright (c) 2026 Muhammad Revo
  Akbar Alrasyid. See `LICENSE`. The MIT grant covers code/docs only.
- Embryo positions (`data/embryo.columnar.json`): adapted from Ryan
  Christensen, Mark W. Moyle, Hari Shroff and Peter Hirsch, "3D+time
  nuclei tracking dataset of diSPIM lightsheet fluorescence microscopy
  time series of C. elegans embryos" (2022), Zenodo,
  https://doi.org/10.5281/zenodo.6460375, licensed CC BY 4.0
  (https://creativecommons.org/licenses/by/4.0/). Changes: embryo 1
  only; `tracks.txt` extracted by HTTP range request and re-encoded;
  coordinates converted (0.1625 µm isotropic) and recentered; values
  may be rounded. Raw data/annotations: Moyle et al., Nature 591,
  99-104 (2021), https://doi.org/10.1038/s41586-020-03169-5; tracks
  extended/curated by Peter Hirsch (Hirsch et al., MICCAI 2022).
  No endorsement by the dataset creators is implied.
- Three.js (`vendor/`): MIT License, Copyright (c) 2010-2023 three.js
  authors. See `vendor/LICENSE-three.txt`.
- Not included: WormGUIDES data, Packer/GEO expression data, raw
  microscopy images. No gene-expression data is bundled or mapped
  onto this embryo.
