# Retina16 — cross-species retinal evolution pipeline

Code for the manuscript *"Gene duplication, photoreceptor identity divergence and
opsin diversification shaped vertebrate retinal evolution"*: comparative
single-cell transcriptomics of 15 vertebrate retinas with an amphioxus neural
outgroup, organised on a shared orthogroup framework (OrthoFinder).

This repository contains only the scripts used by the manuscript (main figures
1–5, Extended Data figures 1–6, Extended Data Tables 1–2).

## Analysis arms

| Arm | Directory | Content |
|---|---|---|
| Shared orthogroup layer | `Code/Pipeline_v2/00_shared`, `config.py` | OG × gene map, species config, Nature-style plotting defaults |
| WGD vs SSD marker evolution | `Code/Pipeline_v2/Photoreceptor/p01–p38` + `99e_figures_wgd_a4.py` | marker enrichment (Fisher OR per species), tau specificity, duplication-age strata, permutation tests; **Fig. 2** |
| Photoreceptor identity & lifestyle | `Code/Pipeline_v2/Photoreceptor/p15–p34` + `99c_figures_pr_a4.py` | rod–cone partitioning, identity factors, nocturnalisation event mapping; **Fig. 3** |
| Colour vision | `Code/Pipeline_v2/ColorVision/c01–c11` + `99b_figures_cv_a4.py` | opsin repertoires, ancestral reconstruction (Mk2), five-site tuning model; **Fig. 4** |
| Müller-glia regeneration | `Code/Regeneration/*.py` (steps 00–13), `result/Regeneration/13_Promoter_cis_motif/scripts/` | MG pseudobulk, differential expression, PGLS, promoter motif scans; **Fig. 5** |
| SAMap validation | `Code/Pipeline_v2/99f_figures_samap_a4.py`, `101`, `102`, `104`, `105_table2_auc.py` | cross-species alignment chains, reciprocal-best-hit validation, Extended Data Table 2 AUCs; **Fig. 1** |
| Extended Data figures | `Code/Pipeline_v2/ed_style/plot_ed_journal.py` | journal-style Extended Data Figs 1–6 |
| Fig. 1a schematic | `Code/huitu.py` | to-scale retinal cell-type drawing |
| Upstream clustering | `Code/upstream/` | OrthoFinder and BUSCO run wrappers |
| Main-figure composites | `99b/99c/99e/99f_*_a4.py`, `result/Regeneration/MainFigure/make_main_figure.py` | assemble panels into Figs 1–5 (`*_main_A4.png/pdf` = manuscript figures) |

`Code/Regeneration/Road2/` and `Code/archive/` hold working copies of earlier
script generations kept for provenance; the executed chain is the top-level
numbered scripts (see `Code/README.md` and `Code/Pipeline_v2/README.md`).

## Environment

* Python ≥ 3.10 with: numpy, pandas, scipy, matplotlib, seaborn, scanpy, anndata,
  statsmodels, scikit-learn, biopython, h5py, pyfaidx, python-docx, python-pptx,
  pillow, lxml (`requirements.txt`).
* [SAMap](https://github.com/iov-fm/SAMap) (separate conda environment recommended).
* [OrthoFinder](https://github.com/davidemms/OrthoFinder) v3.1.5 (protein clustering).
* R (Seurat ecosystem) only for the raw h5ad-conversion preprocessing in `Code/common/`.

## Running

```bash
# 1. adjust data paths in Code/Pipeline_v2/config.py (RESULT root and species data locations)
# 2. orthogroup layer + WGD/SSD-arm outputs (writes result_2/{shared,Photoreceptor,ColorVision,WGDvsSSD})
bash Code/Pipeline_v2/run_all.sh
# 3. Müller-glia regeneration arm (Code/Regeneration, numbered 00–13) and promoter-motif scripts
#    (result/Regeneration/13_Promoter_cis_motif/scripts/)
# 4. main-figure composites: 99b/99c/99e/99f_*_a4.py and result/Regeneration/MainFigure/make_main_figure.py
# 5. Extended Data figures: Code/Pipeline_v2/ed_style/plot_ed_journal.py [1 2 3 4 5 6]
```

Most scripts write tables/figures/logs into `result_2/<arm>/{tables,figures,logs}`
and are independently runnable; `run_all.sh` executes the WGD/SSD arm in
dependency order.

## Data

Public single-cell datasets (GSE152842, GSE236005, GSE148077, GSE137400,
GSE237202–GSE237214 subseries, amphioxus via CNGB STOmics) — species-level details
in the manuscript's Supplementary Table 1.

## Note on paths

Scripts were run with absolute roots under `/data1/lm_data/scRNA/...`; the central
place to change is `Code/Pipeline_v2/config.py` (`RESULT`/`SCRNA`) plus the
`PY` interpreter line in `run_all.sh`.

## Known gaps

Three intermediate tables consumed by the figure scripts
(`marker_wgd_ssd_ratio_summary.tsv`, `p16_go_conserved_WGD.tsv`,
`p26_lifestyle_by_species_noMacaca.tsv`) were produced by ad-hoc aggregation
steps whose scripts were not preserved; the tables themselves ship with the
analysis outputs.
