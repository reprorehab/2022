# ReproRehab 2022 — Pod 4 MATLAB Code

Code-only snapshot of the 2022–2023 ReproRehab Pod 4 MATLAB analysis scripts, helper functions, and partial least squares example.

- **Author:** Zachary Wright (`zack-wright`)
- **Source Repository & Datasets:** [`zack-wright/ReproRehab_pod4_Matlab`](https://github.com/zack-wright/ReproRehab_pod4_Matlab)

## Accompanying `.mat` Datasets

To keep this repository focused on code, the large `.mat` data files are not duplicated here. Download them directly from [`zack-wright/ReproRehab_pod4_Matlab`](https://github.com/zack-wright/ReproRehab_pod4_Matlab):

- `3minRestEEGTFPower.mat`
- `free exploration data/` (`ndata_s01_healthy.mat`, `ndata_s01_stroke.mat`, `ndata_s02_healthy.mat`, `ndata_s02_stroke.mat`)
- `partial least squares example/` (`DF_hists_40bins_p1top99StrokeRange2_NOSPEED_v4_day1PLSR.mat`, `DF_y_Outcomes_day1.mat`)

## Contents

- [`free_explore_analysis.m`](free_explore_analysis.m) & [`free_explore_analysis_v1.m`](free_explore_analysis_v1.m) — Free exploration analysis scripts
- [`my_functions/`](my_functions/) — Helper functions (`butterx.m`, `dbl_diff.m`, `get_outlineXY.m`, `histcount2.m`)
- [`partial least squares example/`](partial%20least%20squares%20example/) — Partial least squares example script and `README.txt`
- [`free exploration data/README ndata.txt`](free%20exploration%20data/README%20ndata.txt) — Description of the free exploration dataset variables
