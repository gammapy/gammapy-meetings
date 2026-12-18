# Gammapy Developer Meeting 
 * Friday, December 18, 2026, at 2 pm (CET) 
 * Gammapy Developer Meeting on Zoom (direct link on Slack) 

Attendees: 

# Agenda
## General information

- On-going effort to determine coverage of CTAO use cases in view of the SAT release validation
  - A first survey has been performed listing a number of covered use cases and a few missing cases (mostly around pulsars/periodicity)
  - the effort will be continued to reach a release during Q1 of 2027
- Definition of to roadmap to v2.3
  - Effort is underway. A meeting early January to decide on the missing things.
- Discussion on a possible early v2.3 release to cover all issues found by agents recently as well as cover the major elements of projects such as PIG 33
  - SAT release could be based on the v2.3 provided it is released early enough. Validation effort is underway, it only requires updating from 2.2 to 2.3.
  - Prioritization must be finely made to determine was has to be part of 2.3 and what can come later
  - to be decided early January  


## Ongoing projects

## Any other business

# Automatic activity report

### PRs opened last week (less than 8 days ago): 
* [#7200](https://github.com/gammapy/gammapy/pull/7200) Add rule S102, S301 and S307 to ruff - Régis Terrier
* [#7196](https://github.com/gammapy/gammapy/pull/7196) Adaptive ring: theta * scale instead of /, so adaptivity never triggers - Quentin Remy
* [#7195](https://github.com/gammapy/gammapy/pull/7195) Fix `reduces_over_axes` weights if more than one non-spatial axis - Quentin Remy
* [#7194](https://github.com/gammapy/gammapy/pull/7194) Cleanup `create_global_dataset` - Quentin Remy
* [#7188](https://github.com/gammapy/gammapy/pull/7188) Fix `ContinuumPrimaryFlux.evaluate` to use the mass from `args` - Alexander Cerviño Cortínez
* [#7184](https://github.com/gammapy/gammapy/pull/7184) Improve `split_dataset` function - Quentin Remy
* [#7183](https://github.com/gammapy/gammapy/pull/7183) Fix `reproject_by_image` for maps with more than one non-spatial axis - Quentin Remy
* [#7178](https://github.com/gammapy/gammapy/pull/7178) Fix MapDataset.peek layout and aspect warning - Bruno Khélifi
* [#7177](https://github.com/gammapy/gammapy/pull/7177) Fix the obs.peek for HAWC - Bruno Khélifi
* [#7176](https://github.com/gammapy/gammapy/pull/7176) Fix some peek functions - Bruno Khélifi
* [#7171](https://github.com/gammapy/gammapy/pull/7171) Preserve order in LabelMapAxis.from_table - Quentin Remy
* [#7168](https://github.com/gammapy/gammapy/pull/7168) Cleanup: remove unused npred computation from FluxCollectionEstimator - Quentin Remy

### PRs merged last week (less than 8 days ago): 
* [#7193](https://github.com/gammapy/gammapy/pull/7193) Add axis_name parameter to plot_grid for multi-axis maps - Ayush Chauhan
* [#7192](https://github.com/gammapy/gammapy/pull/7192) Raise clear error when obs_table is missing in HLI observation selection - Ayush Chauhan
* [#7191](https://github.com/gammapy/gammapy/pull/7191) Remove regions FITS include workaround in RegionGeom.from_hdulist - Ayush Chauhan
* [#7189](https://github.com/gammapy/gammapy/pull/7189) Include default for `ndecades` in `DMProfile.integral()` - Alexander Cerviño Cortínez
* [#7186](https://github.com/gammapy/gammapy/pull/7186) Remove --src from dataset download - Alexander Cerviño Cortínez
* [#7185](https://github.com/gammapy/gammapy/pull/7185) Fix Analysis and Workflow observation selection when datastore has no obs-index table - Tejas S
* [#7181](https://github.com/gammapy/gammapy/pull/7181) Backport PR #7163 on branch v2.0.x (Fix region_circle_to_ellipse using radius instead of diameter) - Lumberbot (aka Jack)
* [#7180](https://github.com/gammapy/gammapy/pull/7180) Backport PR #7172 on branch v2.2.x (Fix  WcsGeom init from a CD-matrix header) - Lumberbot (aka Jack)
* [#7179](https://github.com/gammapy/gammapy/pull/7179) Backport PR #7172 on branch v2.0.x (Fix  WcsGeom init from a CD-matrix header) - Lumberbot (aka Jack)
* [#7174](https://github.com/gammapy/gammapy/pull/7174) Backport PR #7170 on branch v2.2.x (Observation.tstop uses last GTI ) - Lumberbot (aka Jack)
* [#7173](https://github.com/gammapy/gammapy/pull/7173) Backport PR #7170 on branch v2.0.x (Observation.tstop uses last GTI ) - Lumberbot (aka Jack)
* [#7172](https://github.com/gammapy/gammapy/pull/7172) Fix  WcsGeom init from a CD-matrix header - Quentin Remy
* [#7170](https://github.com/gammapy/gammapy/pull/7170) Observation.tstop uses last GTI  - Quentin Remy
* [#7169](https://github.com/gammapy/gammapy/pull/7169) Cleanup: update shell evaluate unit to be in sr-1 - Quentin Remy
* [#7167](https://github.com/gammapy/gammapy/pull/7167) Backport PR #7148 on branch v2.2.x (Fix Fermi catalog Gaussian sigma) - Lumberbot (aka Jack)
* [#7166](https://github.com/gammapy/gammapy/pull/7166) Backport PR #7148 on branch v2.0.x (Fix Fermi catalog Gaussian sigma) - Lumberbot (aka Jack)
* [#7165](https://github.com/gammapy/gammapy/pull/7165) Backport PR #7150 on branch v2.2.x (Fix SineTemporalModel.integral) - Lumberbot (aka Jack)
* [#7164](https://github.com/gammapy/gammapy/pull/7164) Backport PR #7150 on branch v2.0.x (Fix SineTemporalModel.integral) - Lumberbot (aka Jack)
* [#7163](https://github.com/gammapy/gammapy/pull/7163) Fix region_circle_to_ellipse using radius instead of diameter - None
* [#7162](https://github.com/gammapy/gammapy/pull/7162) Handle missing obs_table in Analysis._make_obs_table_selection - DINESH KUMAR
* [#7153](https://github.com/gammapy/gammapy/pull/7153) Minor docs fixes - Kirsty Feijen
* [#7150](https://github.com/gammapy/gammapy/pull/7150) Fix SineTemporalModel.integral - Christoph Deil
* [#7148](https://github.com/gammapy/gammapy/pull/7148) Fix Fermi catalog Gaussian sigma - Christoph Deil
* [#7147](https://github.com/gammapy/gammapy/pull/7147) Update PULL_REQUEST_TEMPLATE.md - Kirsty Feijen
* [#7129](https://github.com/gammapy/gammapy/pull/7129) Fix fill value in HpxNDMap interpolation - Júlia Mamprim

### issues opened last week (less than 8 days ago): 
* [#7201](https://github.com/gammapy/gammapy/issues/7201) Slicing a dataset does not propagate custom attributes to the new dataset object - Arnau Aguasca-Cabot
* [#7199](https://github.com/gammapy/gammapy/issues/7199) WcsNDMap.binary_dilate with FFT returns empty mask for isolated True pixels - vivid
* [#7198](https://github.com/gammapy/gammapy/issues/7198) FluxPoints: ECSV round-trip silently changes the reference flux columns (reference model is not serialised) - None
* [#7197](https://github.com/gammapy/gammapy/issues/7197) MapAxis requires sorted edges in ascending order but does not document this - Tomas Bylund
* [#7187](https://github.com/gammapy/gammapy/issues/7187) `ContinuumPrimaryFlux.evaluate` ignores its `mass` argument - Alexander Cerviño Cortínez
* [#7182](https://github.com/gammapy/gammapy/issues/7182) Remove regions FITS include workaround in RegionGeom.from_hdulist (upstream fixed, regions>=0.9 required) - Apitory
* [#7175](https://github.com/gammapy/gammapy/issues/7175) Solve issues from automated check - Régis Terrier

 report created at 18/12/2026, 07:45:14
