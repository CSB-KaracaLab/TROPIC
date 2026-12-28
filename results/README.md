# Results

Scores and PyMOL sessions of the comparison of three versions of AlphaFold2-Multimer (v2.1, v2.2, v2.3; called AF2.1,
AF2.2, AF2.3) with AlphaFold3 (AF3) on 280 predicted human-parasite protein complexes from 15 parasite species. The
study is described in the [README one folder up](../README.md). Figure numbers here are those of the manuscript.

## What was run

| Set | Complexes | Input | Versions |
|---|---|---|---|
| Domain-based | 280 | the two interacting domains | AF2.1, AF2.2, AF2.3, AF3 |
| Full-length | 67 (confidence score ≥ 0.80 in at least one version) | full-length sequences | AF2.1, AF2.2, AF2.3, AF3 |
| Cofactors | 1 complex (the human-*T. gondii* pair of Figure 3C), 20 conditions | domain-based or full-length, plus ions, lipids or ligands | AF3 |

- All sets were run with the same setup, which is MassiveFold 1.8.5 (AFmassive 1.1.11 for AF2, AlphaFold3 3.0.3)
  on MareNostrum 5 with the template cut-off 2026-10-28. The parameter files are in `../parameters/`.
- AF2 gives five models per version (one prediction per network). AF3 gives five samples from one seed.
- The confidence score is CS = 0.8 · ipTM + 0.2 · pTM.
- The top-ranking model of an AF2 version is the model with the highest CS of its five. For AF3 it is the sample
  that AF3 ranks first (`ranked_0`).
- The structural similarity between two models is measured with DockQ 2.1.3 and default settings.

## Folders

| Folder | Content |
|---|---|
| `scores/` | The scores as CSV files in the folders `domain_domain/`, `full_length/` and `cofactors/`. Each has the confidence scores of AF2 and of AF3 and the DockQ scores, and `domain_domain/` also has the eff_nseq values. `baptista_benchmark/` holds the tables of the benchmark of Baptista et al. (2025). `README.md` describes every file. |
| `scores/summary_tables/` | The comparisons of the manuscript as ready-to-read tables (CSV files), listed under "Tables" below. `confidence_scores_and_eff_nseq_280_complexes.csv` is the whole score table of the 280 complexes. |
| `pymol_sessions/` | PyMOL sessions of the 67 complexes with a confidence score of at least 0.80 in at least one version, described under "PyMOL sessions and structures" below. |

## Data behind the figures

The figures are in the manuscript.

| Figure | Shows | Data |
|---|---|---|
| 1, S1, S2 | Confidence scores, ipTM and pTM of the four versions, also per parasite species | `scores/summary_tables/confidence_scores_and_eff_nseq_280_complexes.csv`, all models in `scores/domain_domain/confidence_scores_AF2.csv` and `confidence_scores_AF3.csv` |
| 2 | Version pairs coloured by DockQ | `scores/summary_tables/confidence_scores_and_dockq_<version pair>.csv`, all pairs in `scores/domain_domain/dockq_scores.csv` |
| 3 | The four representative cases, domain-based input | their sessions in `pymol_sessions/`, their models in the archive |
| 4A, S3 | Domain-based against full-length scores of the 67 complexes | `scores/summary_tables/confidence_scores_and_dockq_full_length_vs_domain_based_AF2.3_AF3.csv`, all versions in `scores/full_length/` |
| 4B, S4 | The human-*T. gondii* pair of Figure 3C with cofactors, with the confidence score and DockQ of the 20 conditions | `scores/summary_tables/confidence_scores_and_dockq_cofactor_conditions_AF3.csv`, all samples in `scores/cofactors/`, models in the archive |
| 4C, S5, S6 | eff_nseq against confidence score, per species and per confidence-score bin | `scores/summary_tables/confidence_scores_and_eff_nseq_280_complexes.csv` (`scores/domain_domain/eff_nseq.csv`) |
| 5, S7 | Benchmark of Baptista et al. (2025) | `scores/baptista_benchmark/` |

## Tables

The folder `scores/summary_tables/` gives the comparisons of the manuscript as tables that are ready to read. They hold
the top-ranking models only, with values rounded to two decimals. The file names say what is in them.

| File | Content | Used for |
|---|---|---|
| `confidence_scores_and_eff_nseq_280_complexes.csv` | The whole score table. CS, ipTM and pTM of the four versions and eff_nseq (both chains and their geometric mean) for all 280 complexes. An asterisk marks the 67 complexes with CS ≥ 0.80 in at least one version. | Figures 1, 4C, S1, S5 and S6 |
| `confidence_scores_and_dockq_AF2.1_vs_AF2.2.csv` | AF2.1 against AF2.2. The complexes with CS ≥ 0.80 in at least one of the two versions, their two scores and the DockQ between the two models. | Figure 2, Table 2 |
| `confidence_scores_and_dockq_AF2.1_vs_AF2.3.csv` | The same for AF2.1 against AF2.3 | Figure 2, Table 2 |
| `confidence_scores_and_dockq_AF2.2_vs_AF2.3.csv` | The same for AF2.2 against AF2.3 | Figure 2, Table 2 |
| `confidence_scores_and_dockq_AF2.1_vs_AF3.csv` | The same for AF2.1 against AF3 | Figure 2, Table 2 |
| `confidence_scores_and_dockq_AF2.2_vs_AF3.csv` | The same for AF2.2 against AF3 | Figure 2, Table 2 |
| `confidence_scores_and_dockq_AF2.3_vs_AF3.csv` | The same for AF2.3 against AF3 | Figure 2, Table 2 |
| `confidence_scores_and_dockq_full_length_vs_domain_based_AF2.3_AF3.csv` | The 67 high-confidence complexes. Domain-based and full-length CS and the DockQ between the two models, for AF2.3 and AF3. | Figures 4A and S3, Table 3 |
| `confidence_scores_and_dockq_cofactor_conditions_AF3.csv` | The 20 cofactor conditions of the human-*T. gondii* pair of Figure 3C. CS, ipTM, pTM and DockQ against the full-length and the domain-based model without cofactors. | Figures 4B and S4 |

The scores of all models, not only the top-ranking ones, are in the other folders of `scores/`.

## PyMOL sessions and structures

`pymol_sessions/` has sessions for the 67 complexes that reached a confidence score of at least 0.80 in at
least one of the four versions with domain-based input. The other 213 complexes have no session. Each of the 67 has
one session with its domain-based models (`domain_domain/`) and one with its full-length models (`full_length/`). A
session holds the top-ranking model of AF2.1, AF2.2, AF2.3 and AF3, superposed and drawn as cartoon coloured by pLDDT.
The confidence score and the DockQ are in the object names and in the file name, for example
`048_human-linfantum_ENSP00000249356_XP_001470161.1_DockQ_AF2.3_vs_AF3_0.93.pse.gz`.

The files are gzip-compressed. PyMOL 3 opens them directly (`load <file>.pse.gz`). A single one can be unpacked with
`gunzip -k <file>.pse.gz`. `pymol_sessions/README.txt` describes what is in a session.

The structures as coordinate files are in the Aperta archive ([https://doi.org/10.48623/aperta.263580](https://doi.org/10.48623/aperta.263580)). The archive holds all five models of
every version for the 280 domain-based and the 67 full-length complexes (PDB files for AF2, mmCIF files for AF3), and
the five AF3 models of each of the 20 cofactor conditions. The `model` column of the confidence score files in
`scores/` carries the model name that is also in the file name of the archive, and the `top_ranking` column marks the
top-ranking model of every version. The archive also holds the input sequences, the JSON score files, the pickle
files (PAE and pLDDT) and the alignment files of the runs.
