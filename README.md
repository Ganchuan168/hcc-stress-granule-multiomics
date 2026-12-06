# hcc-stress-granule-multiomics

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24896146.svg)](https://doi.org/10.5281/zenodo.24896146)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**Project:** Stress granule pathway activity and the immunosuppressive microenvironment in hepatocellular carcinoma: a multi-omics study with external transferability analysis of machine-learning models

**Version:** 1.0  
**Release date:** 6 December 2026  
**Archived DOI:** [10.5281/zenodo.24896146](https://doi.org/10.5281/zenodo.24896146)

**Authors**

- Chuan Gan, School of Basic Medicine, Guangxi University of Chinese Medicine, Nanning 530200, China. ORCID: 0009-0004-8207-8430
- Lu Gan, Zhangmu Town Central Health Center, Fumian, Yulin 537026, China. ORCID: 0009-0007-6753-7389
- Meng Xia (corresponding author), School of Basic Medicine, Guangxi University of Chinese Medicine, 13# Wuhe Road, Qingxiu District, Nanning, Guangxi 530200, China. ORCID: 0000-0001-8075-9698. E-mail: xiam@gxtcmu.edu.cn

---

## 1. Repository Structure

This repository archives the analysis code, key intermediate result tables, and gene lists used in the manuscript. It is intended to make the computational workflow inspectable and reproducible. It does **not** redistribute the raw public datasets, which remain available from their original repositories under their own terms.

```text
.
├── README.md                     this file
├── LICENSE                       CC BY 4.0 notice
├── analysis/
│   ├── *.R, *.py                 analysis and figure scripts
│   ├── README.md                 pipeline documentation (Chinese)
│   ├── README_figures_en.md      English figure-script notes
│   ├── requirements.txt          Python dependencies
│   ├── sessionInfo.txt           R session and package versions
│   └── out/                      derived result tables used in the manuscript
