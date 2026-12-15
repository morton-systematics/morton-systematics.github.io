---
# Built by Claude (Claude Code, claude-opus-5-5) in an interactive session with Andrew Hipp, 2026-12-14.
# Text adapted from the archived lab site (archive-lab/dataAndCode.html). R files copied from archive-lab/code/.
permalink: /data-and-code/
title: Data & Code
---

This is kind of an old and funky pile of R code used in publications over the years, _mostly_ from before I switched to GitHub. [That's probably a better place to go for most of our recent work](https://github.com/andrew-hipp), and most papers I've done analysis for over the past decade have a repository there. But here there are also some functions of potentially general use that I would be sad if I lost track of. Code is commented, but there is no other documentation. Most functions were written for our own use, so please get in touch if you have questions.

## Phylogenetic comparative analysis

- Molecular dating using the ITS clock calibrations of Kay et al. 2006 (*BMC Evolutionary Biology* 6:36), drawing node depths from a BEAST posterior conditioned on the calibrations reported by Kay et al. [R](/assets/code/phylAnalysis_beastITSdating.R)
- Permutations and partial regression analyses used in Pearse and Hipp: [Bayes trees analyses (zip)](/assets/code/Pearse-and-Hipp-BayesRfiles.zip), [Mantel tests (R)](/assets/code/phylAnalysis_Mantel.R)
- Ornstein-Uhlenbeck simulations and support functions for ouch: [R](/assets/code/phylAnalysis_ouSim.R), [R](/assets/code/phylAnalysis_ouchSupportFunctions.R)
- MATICCE: mapping transitions in continuous character evolution. [CRAN](https://cran.r-project.org/package=maticce)

## Population genetics

- Merging AFLP datasets (1/0 format) and exporting to STRUCTURE and PC-ORD. [R](/assets/code/popGen_AFLPmerge.R)
- Importing raw ABI binary genotype output and converting to a 1/0 file. [R](/assets/code/popGen_aflp.R)
- Importing microsatellite data from GeneMapper (ABI) and exporting to STRUCTURE and GenePop. [R](/assets/code/popGen_microsat.R)
- Distance matrices: Nei's unbiased genetic distance [R](/assets/code/popGen_neiD.R) and the haversine distance [R](/assets/code/popGen_haversine.R)
- Partial Mantel tests with any number of predictor matrices. [R](/assets/code/popGen_mantelMultiple.R)

## Miscellaneous

- Information-criterion weights for a vector of deviances and sample sizes. [R](/assets/code/misc_informationCriterion.R)
- Removing all-zero columns from a Phylip file. [R](/assets/code/misc_remove0s.R)
- Parsing herbarium name data with approximate matching to names lists. [R](/assets/code/herbParse.v2.R)
- Parsing out author names. [R](/assets/code/parsingOutAuthorNames.R)
