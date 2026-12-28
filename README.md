# ACROSS: AlphaFold Confidence scoRes acrOSS versions on human-parasite interactions

<p align="center"><img width="620" alt="Graphical abstract: the same interface, modelled with AlphaFold2-Multimer v2.3 and AlphaFold3, receives different confidence scores" src="graphical-abstract.png"></p>

[![DOI:TEMP-PAPER-DOI](https://img.shields.io/badge/DOI-TEMP--PAPER--DOI-B31B1B.svg)](https://doi.org/TEMP-PAPER-DOI)

This repository holds the data of our paper "AlphaFold2 and AlphaFold3 Assign Different Confidence Scores to Largely Similar Human-Parasite Interfaces". It gives the scores, PyMOL sessions and parameter files of our comparison of AlphaFold3 (AF3) with three versions of AlphaFold2-Multimer (AF2.1, AF2.2 and AF2.3) on 280 predicted human-parasite interactions. With this comparison we test whether a confidence score threshold transfers between AlphaFold versions.

The input sequences, the predicted models, the JSON score files, the pickle files and the alignment files of the domain-based, the full-length and the cofactor runs are deposited at Aperta and can be accessed from [https://doi.org/10.48623/aperta.263580](https://doi.org/10.48623/aperta.263580).

### Dataset

This work builds upon the study of Cuesta-Astroz et al., which predicted the interactions between human proteins and the proteins of 15 eukaryotic parasites (_Trichinella spiralis, Toxoplasma gondii, Trypanosoma brucei, Schistosoma mansoni, Plasmodium vivax, Plasmodium knowlesi, Leishmania infantum, Leishmania donovani, Leishmania braziliensis, Cryptosporidium parvum, Giardia lamblia, Trypanosoma cruzi, Plasmodium falciparum, Cryptosporidium hominis,_ and _Leishmania mexicana_) with an orthology-based interactome mapping pipeline (Cuesta-Astroz et al. 2019). The dataset of this study is the resulting set of [280 predicted domain-domain interactions](results/scores/summary_tables/confidence_scores_and_eff_nseq_280_complexes.csv).

### Structural modeling

We modeled each interaction with AF2.1, AF2.2 and AF2.3 (Evans et al. 2021) and with AF3 (Abramson et al. 2024) through MassiveFold v1.8.5 (Raouraoua et al. 2024) on the MareNostrum 5 supercomputer of the Barcelona Supercomputing Center. The AF2 versions were run with AFmassive v1.1.11. All versions were run in the same software environment, with the same template structures and the same template cut-off date (max_template_date=2026-10-28). For five _S. mansoni_ complexes, the AF2 alignment failed with the UniRef30 release used for all other complexes (2021_03), so these five were aligned with the newer release (2023_02). The parameter files, including the one of these five complexes, are given in _[parameters](parameters/)_. Five models were generated per version. For each AF2 version, the model with the highest confidence score (CS = 0.8 × ipTM + 0.2 × pTM) was selected. For AF3, the model with the highest AF3 ranking score was selected and its CS was computed with the same equation.

The 67 complexes that had a CS of at least 0.80 in at least one version were modeled again with the full-length sequences of the two proteins, with the [same parameter files](parameters/). For one of them, the human-_T. gondii_ pair ENSP00000354554 and TGME49_046540, we ran 20 further AF3 predictions in the presence of ions, membrane lipids or ligands, each with its own [parameter file](parameters/AF3/cofactors/). The top-ranking models of the 67 complexes are given as [PyMOL sessions](results/pymol_sessions/), one with the domain-based and one with the full-length models of each complex, in which the four versions are superposed.

### Interface similarity

The structural similarity [between the models of two versions](results/scores/domain_domain/dockq_scores.csv), and [between the full-length and the domain-based model](results/scores/full_length/dockq_scores.csv) of the same version, was measured with DockQ v2.1.3 (Basu and Wallner 2016, Mirabello and Wallner 2024). Interfaces were classified as highly similar at DockQ ≥ 0.80, moderately similar at 0.49 ≤ DockQ < 0.80 and acceptably similar at 0.23 ≤ DockQ < 0.49. Models below a DockQ of 0.23 were classified as dissimilar.

## Contents

The scores and PyMOL sessions are in the folder _[results](results/)_ and the parameter files in the folder _[parameters](parameters/)_. Each folder has a README that describes its files, and the [results README](results/README.md) also lists the data behind each figure.

| Content | Where |
|---|---|
| Scores of the 280 complexes (CS, ipTM, pTM, eff_nseq) | [score table](results/scores/summary_tables/confidence_scores_and_eff_nseq_280_complexes.csv) |
| DockQ between two versions | [summary tables](results/scores/summary_tables/) |
| Full-length against domain-based models | [comparison table](results/scores/summary_tables/confidence_scores_and_dockq_full_length_vs_domain_based_AF2.3_AF3.csv) |
| Cofactor conditions (AF3) | [cofactor table](results/scores/summary_tables/confidence_scores_and_dockq_cofactor_conditions_AF3.csv) |
| Scores of all models | [scores](results/scores/) |
| PyMOL sessions of the 67 complexes | [pymol_sessions](results/pymol_sessions/) |
| Parameter files | [parameters](parameters/) |
| Input sequences, all models and run outputs | [Aperta](https://doi.org/10.48623/aperta.263580) |

#### Contact information:

- <sub>Burcu Ozden: burcu.ozden@ibg.edu.tr</sub>
- <sub>Buse Şahin: buse.sahin@ibg.edu.tr</sub>
- <sub>Ezgi Karaca: ezgi.karaca@ibg.edu.tr</sub>

#### Notes:

<sub>Compared with our [bioRxiv preprint](https://doi.org/10.1101/2024.09.19.613643), all models were computed again with one setup, so that the three AF2 versions and AF3 use the same template structures and the same template cut-off date, and the dataset has 280 interactions instead of 276. The files of the preprint are in the [previous version](https://github.com/CSB-KaracaLab/TROPIC/tree/d6190dd31eadca48d9c4aa088d1c92870a4fe216) of this repository.</sub>

### References

Abramson, J., Adler, J., Dunger, J., Evans, R., Green, T., Pritzel, A., ... & Jumper, J. M. (2024). Accurate structure prediction of biomolecular interactions with AlphaFold 3. Nature, 630(8016), 493-500. https://doi.org/10.1038/s41586-024-07487-w

Basu, S., & Wallner, B. (2016). DockQ: A quality measure for protein-protein docking models. PLoS ONE, 11(8). https://doi.org/10.1371/journal.pone.0161879

Cuesta-Astroz, Y., Santos, A., Oliveira, G., & Jensen, L. J. (2019). Analysis of Predicted Host-Parasite Interactomes Reveals Commonalities and Specificities Related to Parasitic Lifestyle and Tissues Tropism. Frontiers in immunology, 10, 212. https://doi.org/10.3389/fimmu.2019.00212

Evans, R., O’Neill, M., Pritzel, A., Antropova, N., Senior, A., Green, T., ... & Hassabis, D. (2021). Protein complex prediction with AlphaFold-Multimer. biorxiv, 2021-10.

Mirabello, C., & Wallner, B. (2024). DockQ v2: improved automatic quality measure for protein multimers, nucleic acids, and small molecules. Bioinformatics, 40(10), btae586. https://doi.org/10.1093/bioinformatics/btae586

Raouraoua, N., Mirabello, C., Véry, T., Blanchet, C., Wallner, B., Lensink, M. F., & Brysbaert, G. (2024). MassiveFold: unveiling AlphaFold’s hidden potential with optimized and parallelized massive sampling. Nature Computational Science, 4(11), 824-828. https://doi.org/10.1038/s43588-024-00714-4
