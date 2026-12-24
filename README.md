# LineageScope, Zenodo demo (app-zenodo/)

Public-demo build on openly licensed data. Copied from `app-round67/`
(visual best, ~8.7) and re-pointed at a single tracked embryo from
Zenodo. **Not deployed, not posted.** Deployment waits for Revo's
approval.

## Data

- Source: Christensen, Moyle, Shroff & Hirsch, *3D+time nuclei
  tracking dataset of diSPIM lightsheet fluorescence microscopy time
  series of C. elegans embryos*, Zenodo record 6460375,
  doi:10.5281/zenodo.6460375, **CC BY 4.0**, access open.
- File used: `nih_ls.zip` (27,046,236,359 B), embryo 1 only,
  `nih-ls/nih_diSPIM_deconv_1/tracks/tracks.txt` (5,736,188 B),
  range-extracted without downloading the archive
  (`../zenodo-demo/range_extract.py`).
- Raw data and annotations: Moyle et al., *Structural and
  developmental principles of neuropil assembly in C. elegans*,
  Nature 591, 99-104 (2021), doi:10.1038/s41586-020-03169-5. Please
  cite it too, as the dataset record asks.
- The tracks were extended and curated by Peter Hirsch (Max
  Delbrueck Center) for Hirsch et al., *Tracking by weakly-supervised
  learning and graph optimization for whole-embryo C. elegans
  lineages*, MICCAI 2022.
- Attribution is on the page itself (credit line under the headline,
  full text in Details), not only here.

## Conversion

`../zenodo-demo/convert_tracks.py` writes `data/embryo.json` and
`data/embryo.columnar.json` in the same schema as `../pipeline/`
(parent and fate derived from lineage naming by
`pipeline/positions.py`).

- 110,899 rows, 1,332 named cells, 110,899 positions, no time gaps,
  no duplicate (name, t). Max 595 cells in one frame; 561 at the
  default frame, 592 at the last.
- Display frame f = source t + 1, frames 1 to 379. The dataset runs
  at 1 min/frame, so frame f is t = f - 1 minutes, t = 0 to 378.
  Frame and minutes are both shown in the UI.
- Coordinates keep true aspect: one shared scale on all three axes.
  Source voxels are isotropic at 0.1625 um/px; x spans 48-369 px,
  y 53-207, z 33-189. Display units centre each axis on its midrange
  with 1 unit = 160.5 px = 26.08 um, so x spans [-1, 1] and y/z span
  about [-0.48, 0.48]. No axis is flipped and nothing is stretched:
  anterior (AB) sits at lower x than P1 at t = 0, so anterior is -x.
  This embryo is flatter on screen than the parent build because the
  aspect is real; the camera sits closer to compensate.
- The E lineage reaches 16 cells at t = 270 min (frame 271, the
  default view) and 20 by the end. After t = 270 the embryo twitches,
  so late positions carry extra caution; the story beat and Details
  say so.
- `parity-check.py` verifies the app data against `tracks.txt`
  exactly: counts, per-frame counts, names, birth/death, parent/fate,
  and positions inverting to source pixels (max error 0.0001 px;
  columnar vs embryo.json maxErrMilli 0).

## What changed from app-round67

- Frame range 1-379 everywhere (scrub, tree axis, story, play,
  prefetch, payload), default frame 271.
- Gene mode disabled honestly: expression shards are not bundled in
  this hosted demo, so the gene button and input are visible but
  disabled with the reason, `?mode=gene` announces the same, and
  nothing is fetched. No expression values are mapped onto this
  embryo.
- All copy from the previous dataset removed (source claims, counts,
  story captions recomputed for this embryo). The legacy data
  fallback that loaded the other embryo is gone; columnar only, with
  `?parity=1` comparing against this app's own `data/embryo.json`.
- Camera distances retuned for the flatter true-aspect egg.

## Run / check

```sh
python3 ../zenodo-demo/convert_tracks.py   # rebuild data
python3 parity-check.py                    # exact parity vs tracks.txt
node shoot.mjs                            # screenshots + QA snapshot
# serve the lineagescope root, open /app-zenodo/
```

Screenshot QA is headless SwiftShader only; no FPS claim. Nothing
here is deployed or posted.
