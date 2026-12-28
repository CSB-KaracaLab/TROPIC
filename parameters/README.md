# Parameter files

These are the MassiveFold v1.8.5 parameter files of the runs. The folder `AF2` holds the files of the three
AlphaFold2-Multimer versions (AF2.1, AF2.2 and AF2.3), which MassiveFold runs through AFmassive. The folder `AF3`
holds the files of AlphaFold3 (AF3). The AF2 settings are also listed in Table S2 of the manuscript.

| File | Used for |
|---|---|
| `AF2/base_afmassive.json` | AF2.1, AF2.2 and AF2.3 runs of 275 domain-based complexes and of the 67 full-length complexes |
| `AF2/max_res_afmassive.json` | AF2.1, AF2.2 and AF2.3 runs of five *S. mansoni* complexes |
| `AF3/base_af3.json` | AF3 runs of all 280 domain-based complexes and of the 67 full-length complexes |
| `AF3/cofactors/` | AF3 runs of one complex with ions, membrane lipids and ligands, one file per condition (20 files) |

## Base files

The two base files hold the settings that all runs share. Templates are used with `max_template_date` set to
2026-10-28 in both. With `base_afmassive.json`, the five networks of each AF2 version give one model each, with
three recycles (`max_recycles`) and the full databases (`db_preset`). With `base_af3.json`, AF3 gives five samples
(`num_diffusion_samples`) from one seed, with paired and unpaired alignments.

The domain-based and the full-length runs used the same base files. Only the input, output and log folders and the
time limits of the jobs were changed between the sets.

We do not give a parameter file for every run. All complexes of a set were run with the same file and only the
input sequence changes from one complex to the next. A file per complex would repeat the same content for each of
the 280 complexes.

## Five *S. mansoni* complexes

`max_res_afmassive.json` was used for the five complexes that share the parasite protein Smp_171460. These are
`ENSP00000226730_Smp_171460__mRNA`, `ENSP00000228434_Smp_171460__mRNA`, `ENSP00000262262_Smp_171460__mRNA`,
`ENSP00000302648_Smp_171460__mRNA` and `ENSP00000339007_Smp_171460__mRNA`.

The HHblits alignment of the parasite chain failed with UniRef30 2021_03, the release used for all other complexes.
These five complexes were therefore aligned with UniRef30 2023_02 (`uniref_database`). This is the only effective
difference from the base file. The file also sets `max_res` to 35000, but MassiveFold v1.8.5 does not read this
setting. All other settings are the same.

AF3 does not use UniRef30, so its runs of these five complexes used `base_af3.json` like all other complexes. There
is no separate AF3 file for them.

## Cofactor runs

The files in `AF3/cofactors` belong to the human-*T. gondii* pair ENSP00000354554 and TGME49_046540. Each file is
`base_af3.json` with the cofactors of one condition added under `ligand`, as one CCD code per copy. Files with
`full_length` in their name were run with the full-length sequences and the others with the domain-based sequences.
The cofactors and copy numbers of every condition are also listed in `../results/scores/cofactors/conditions.json`.

## Paths

The files are given as they were used on MareNostrum 5, so they contain the folders of the cluster (`/gpfs/...`).
To use a file elsewhere, set `data_dir`, `input_dir`, `output_dir`, `logs_dir` and the other folders to your own.
The entries under `custom_params` are queue names and time limits of MareNostrum 5.
