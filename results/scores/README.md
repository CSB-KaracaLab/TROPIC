# Score files

All scores are given as CSV files, in one folder per set of runs. The version names are AF2.1, AF2.2 and AF2.3
(AlphaFold2-Multimer v2.1, v2.2 and v2.3) and AF3 (AlphaFold3). The confidence score is 0.8 × ipTM + 0.2 × pTM.
A complex is named by its organism pair (for example `human-tgondii`) and its pair of protein IDs.
The folders of the three sets hold all models. The top-ranking models alone are given as ready-to-read tables in `summary_tables/`.

## `domain_domain/` (280 complexes, domain-based input)

| File | Content |
|---|---|
| `confidence_scores_AF2.csv` | Confidence score, ipTM and pTM of the five models of each AF2 version (4200 rows). `top_ranking` is `yes` for the model with the highest confidence score of its version. |
| `confidence_scores_AF3.csv` | The same for the five AF3 samples (1400 rows), with the rank and the ranking score AF3 gives them. `top_ranking` is `yes` for the sample AF3 ranks first. |
| `dockq_scores.csv` | DockQ, iRMSD, LRMSD and fnat between the top-ranking models of two versions, for the 67 complexes with a confidence score of at least 0.80 in at least one version. In `X_vs_Y`, X is the model and Y the reference, which is the more recent version. |
| `eff_nseq.csv` | Effective sequence number (eff_nseq) that hmmbuild reports for the UniRef90 alignment of each chain, read from the alignment logs of the AF2 runs. `eff_nseq_1` is the human chain, `eff_nseq_2` the parasite chain and `geo_mean_eff_nseq` their geometric mean. |

## `full_length/` (the 67 complexes, full-length input)

| File | Content |
|---|---|
| `confidence_scores_AF2.csv` | Confidence score, ipTM and pTM of the top-ranking full-length model of each AF2 version. |
| `confidence_scores_AF3.csv` | The same for the top-ranking AF3 model. |
| `dockq_scores.csv` | DockQ, iRMSD, LRMSD, fnat and fnonnat of the full-length model against the domain-based model of the same version. |

## `cofactors/` (one complex with ions, membrane lipids and ligands, AF3)

The human-*T. gondii* pair ENSP00000354554 and TGME49_046540 (Figure 3C of the manuscript): 20 conditions with cofactors
and the two runs without cofactors (domain-based and full-length).

| File | Content |
|---|---|
| `confidence_scores_AF3.csv` | The five samples of every run. `ipTM` and `pTM` are the values of the whole prediction, cofactors included; `ipTM_protein_pair` is the ipTM of the two protein chains alone. |
| `dockq_scores.csv` | DockQ of the top-ranking model of every run against the full-length and the domain-based model without cofactors. For the full-length runs, the last columns give the share of the protein-protein contacts of the full-length model without cofactors that is kept. |
| `conditions.json` | Cofactors (CCD codes) and copy numbers of every condition. |

The five models of each of the 20 conditions are in the Aperta archive named in the main README (mmCIF, cofactors included).

## `summary_tables/`

The comparisons of the manuscript as tables that are ready to read. They hold the top-ranking models only, with values
rounded to two decimals. The file names say what is in them, and the README one folder up lists them with the figures
and tables of the manuscript they belong to.

## `baptista_benchmark/`

Tables of the benchmark of Baptista et al. (2025) used for Figures 5 and S7, described in its own `README.md`.

DockQ values were computed with DockQ v2.1.3 and default settings. An empty value means that no value could be computed.
