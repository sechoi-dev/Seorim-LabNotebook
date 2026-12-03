---
layout: post
title: "E5 timeseries EN: full 26.8 runs on all three species (Raven)"
date: 2026-12-02 09:00:00 -0800
categories: [E5-coral]
tags: [elastic-net, stability-selection, Apul, Peve, Ptua, raven]
---

After the small test runs
([previous entry]({% post_url 2026-11-04-e5-en-step2-peve-ptua-quickcheck %})), I ran 26.8 on the
full biomineralization gene sets for all three species. These runs take hours, which is too much for
my laptop, so I moved them to the lab server Raven.

## Setting up Raven

- I connect over SSH with a key, on the UW VPN (Husky OnNet). Raven can't be reached off the VPN.
- My working folder is `/home/shared/8TB_HDD_02/schoi42/E5_work/` (`scripts/`, `inputs/`, `runs/`).
  I checked every input file against my laptop copies with md5 checksums.
- I used R 4.5.1 (`/opt/R/R-4.5.1`) and installed the packages into my personal R library. The
  default R on Raven (4.3.3) doesn't have the packages.

## Checking Raven matches my laptop

Before the long runs, I repeated the *A. pulchra* 50-gene test on Raven:

- **1 core:** the results matched my laptop run (any differences were rounding at ~1e-11). It took 19 minutes.
- **8 cores:** 3.6 minutes. Stability selection was identical, but per-gene OOF R² changed by up to
  0.22, while the number of genes with R² > 0.5 stayed at 14. This happens because the inner
  cross-validation folds are random, and the random numbers depend on how the work is split across
  cores. **Single per-gene R² values are therefore noisy**; overall summaries are more reliable. Fixing
  the inner folds (`foldid`) would remove this, and it's on my list to discuss.

## Settings

These are the same settings as Kathleen's 26.6 commands from March 4: full gene sets, her sample
exclusions, alpha 0.2, 100 stability-selection subsamples, a 0.6 threshold, no variance filter, no
plots, and all three layers (lncRNA, miRNA, gene-body methylation). Each species used 8 cores. The
script was `26.8-ElasticNet-stabsel-multispecies.R` (md5 `60f34f48…`).

**One deliberate change from 26.6:** *A. pulchra* now uses `Apul-gene-methylation_75pct.tsv` instead
of `Apul-gene-methylation.tsv`, so all three species use the same kind of methylation file. This
leaves *A. pulchra* with 28,030 predictors instead of 29,829, because methylation features with a
missing value in any sample get dropped.

<!-- TODO: add the 26.8 commit link -->

## Results

All three runs started at 10:58 PM on Dec 1 and finished without errors.

| | *A. pulchra* | *P. evermanni* | *P. tuahiniensis* |
|---|---|---|---|
| Samples × predictors | 39 × 28,030 | 31 × 18,435 | 32 × 23,616 |
| Genes | 469 | 471 | 447 |
| OOF R² > 0.5 | 128 (27%) | 104 (22%) | 107 (24%) |
| OOF R² < 0 | 82 (17%) | 182 (39%) | 111 (25%) |
| Median OOF R² | 0.29 | 0.13 | 0.24 |
| Stable predictor–gene pairs | 10,713 | 8,339 | 8,971 |
| …lncRNA / methylation / miRNA | 9,464 / 1,229 / 20 | 7,251 / 1,082 / 6 | 7,583 / 1,369 / 19 |
| Genes with ≥1 stable predictor | 447 | 406 | 415 |
| Runtime | 4.0 h | 3.3 h | 3.7 h |

What I take from this:

- **Prediction works for some genes and not others.** About a quarter of the genes in each species
  are predicted fairly well (R² > 0.5) in colonies the model hasn't seen. *P. evermanni* is the
  weakest: 39% of its genes are predicted worse than just using the average.
- **lncRNAs make up most of the stable predictors**, followed by gene-body methylation. miRNAs are
  rarely stable, which fits with there being only a few dozen miRNAs against thousands of other
  features.
- **Results differ between species for the same gene.** For the 250 ortholog groups tested in all
  three species, rank correlations of per-gene R² were only 0.13–0.18. Some genes are predicted well
  everywhere (for example, OG_02190: 0.80 / 0.76 / 0.71), but most aren't consistent. Part of this is
  the per-gene noise described above, so I wouldn't interpret individual genes yet.

## Comparing with 26.6

Kathleen's committed 26.6 outputs (`M-multi-species/output/26.6-ElasticNet-stability-selection/`)
can't be compared directly with these runs:

- **26.6 used complementary pairs of 50% subsamples** (200 fits per gene). 26.7/26.8 fit **one 80%
  subsample** per iteration (100 fits). Larger subsamples overlap more and tend to pick the same
  predictors again, so it's no surprise that we get more stable pairs (e.g. *A. pulchra* 10,713
  vs 7,091) spread over more genes. That difference comes from the method; it says nothing about the biology.
- 26.6 labelled Peve and Ptua methylation features as "Other". With 26.8 they're correctly labelled
  "Gene Body Meth".
- 26.6 didn't save OOF R², so there's nothing to compare that against.

## Caveats

- These are associations. A stable predictor helps *predict* a gene's expression; that doesn't show it
  regulates the gene.
- With 8 cores, per-gene R² can shift by up to ~0.2 between runs (see above).
- Preprocessing (VST and scaling) uses all samples, including the held-out colony, and the inner
  cross-validation folds aren't grouped by colony. Both could make R² look a little better than it
  really is.
- Methylation features with any missing value are dropped (about 1,800 for *A. pulchra*, ~9,500 for
  Peve, and ~8,700 for Ptua).

## Files

Local copies (everything except the ~800 MB `*_stabsel_results_full.csv`, which stays on Raven) are in
my `E5_runs/26.8_{Apul,Peve,Ptua}_full_100sub_8core_meth75/` folders, along with a `run_info.txt`
listing inputs, exclusions, arguments, and the exit status.

## Next

1. Discuss with the lab: fixed or colony-grouped inner folds, the stability-selection scheme (pairs vs
   one 80% subsample, and fixing the log text), handling of missing methylation values, and the 5
   unexplained Peve exclusions.
2. Commit 26.8 once the lab is happy with it.

<a href="https://robertslab.github.io/resources/Agentic-Coding-Tools/#five-level-rubric"><img alt="AI Use L4: Substantial" src="https://img.shields.io/badge/AI%20Use-L4%20Substantial-red"></a>
