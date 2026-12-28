PyMOL sessions of the 67 high-confidence complexes
==================================================

The sessions cover a subset of the 280 complexes: the 67 complexes with a confidence score of at least 0.80 in at least one of the four versions (domain-based runs).
The other 213 complexes have no session. Both folders hold the same 67 complexes:
domain_domain/ their domain-based models, full_length/ their full-length models. One session per complex and input type:

  domain_domain/NNN_<organism pair>_<complex>_DockQ_AF2.3_vs_AF3_<value>.pse.gz                              67 sessions
  full_length/NN_<organism pair>_<complex>_full_length_DockQ_vs_domain_AF2.3_<value>_AF3_<value>.pse.gz      67 sessions
  sessions_log.tsv                                                                                           superposition of every version

NNN and NN are the numbers of the complex in the lists of sessions_67_list.txt in this folder.
The files are gzip-compressed. PyMOL 3 opens them directly (load <file>.pse.gz). Otherwise unpack one with
"gunzip -k <file>.pse.gz" and open the .pse file. All 134 sessions take 4.8 GB when unpacked.

What is in a session
  Objects   the model of each version, with its scores in the name:
            domain_domain   AF2.3_CS_0.92_DockQ_vs_AF3_0.93 = AF2.3 model, CS 0.92, DockQ 0.93 against the AF3
                            model of the session. The AF3 object has only its CS (AF3_CS_0.65).
            full_length     AF2.3_CS_0.73_DockQ_vs_domain_0.89 = full-length AF2.3 model, CS 0.73, DockQ 0.89
                            against the domain-based model of the same version. Where DockQ has no value
                            (01, AF2.2), the name has the CS only.
            AF2: highest CS of the version's five models (CS = 0.8 ipTM + 0.2 pTM). AF3: the sample AlphaFold3
            ranks first (ranked_0); its CS is calculated from its ipTM and pTM.
            Chain A is the human protein, chain B the parasite protein.
  Look      cartoon coloured by pLDDT (blue >= 90, cyan 70-90, yellow 50-70, orange < 50),
            transparent surface (transparency 0.8) on one chain, white background.
  Shown     only AF2.3 is switched on. Switch the others on in the object list, or use the scenes
            AF2.1_CS_<value>, AF2.2_CS_<value>, AF2.3_CS_<value>, AF3_CS_<value> (PgDn / PgUp, or the Scene menu):
            a scene shows one version and writes its CS, ipTM, pTM and DockQ in the viewer. Scenes do not change the view.

Which chain carries the surface
  The smaller chain of the domain-domain pair (human in 41 complexes, parasite in 26). The same protein carries it
  in the full-length session, also when it is the longer of the two full-length proteins (40 complexes).

Superposition
  All versions are superposed on AF2.3, on the CA atoms of the chain without surface (the bigger chain of the
  domain-domain pair). In the full-length sessions only the part of that chain that was modelled in the
  domain-domain run is used, so disordered tails and other domains do not affect the fit. Where the fit was worse
  than 3 A (the chain has domains that are arranged differently in the versions; 30 of 402 fits), the largest part
  of the chain that superposes within 3 A is used. All fits are below 3 A after this.
  A full-length session is in the frame of the domain-domain session of the same complex and has the same
  viewing direction.

sessions_log.tsv columns
  session (name without the DockQ part), surface chain, superposition chain, residues of chain A, residues of chain B,
  region used (full-length only), model, RMSD (A), number of CA atoms, how it was fitted
