# Benchmark tables of Baptista et al. 2025 (for Figures 5 and S7)

`Table_S1.csv` (PDB release dates), `Table_S2.csv` (AF2.3 scores and DockQ against the experimental structure) and
`Table_S3.csv` (the same for AF3): supplementary tables of Baptista et al. (Tables S2 and S3 as in their Zenodo record 20360667).

Published data, not part of the runs of this study. Figure 5 uses the complexes released after
30 Sep 2021: 38 bacterial and 55 viral with an AF2.3 model, 36 and 55 with an AF3 model, 91 with both.

`af2.3_vs_af3_model_dockq.csv` (for Figure S7): one row per benchmark complex with a model of both versions (445).
The ipTM, pTM and confidence scores are the published ones. `af2-vs-af3-dockq` is the DockQ (v2.1.3) of the AF2.3 model
against the AF3 model as the reference, `af3-vs-af2-dockq` the other direction; both were computed for this study from
the top-ranked models of the same Zenodo record. An empty value with status `no_reference_interface` means the reference
model has no interface.

The Zenodo record of Baptista et al. (10.5281/zenodo.20360667) is under the CC BY 4.0 licence.
