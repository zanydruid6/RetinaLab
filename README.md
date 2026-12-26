![RetinaLab: Advanced Retinal Fundus Image Analysis cover](cover.png)

<div align="center">

# RetinaLab: Advanced Retinal Fundus Image Analysis

**A MATLAB application for retinal fundus image analysis: vessels, optic disc and cup, lesions, and clinical risk indicators.**

![Fundus](https://img.shields.io/badge/Imaging-Retinal_Fundus-9f1239?style=for-the-badge)
![MATLAB version](https://img.shields.io/badge/MATLAB-R2020b%2B-orange?style=for-the-badge)
[![MATLAB](https://img.shields.io/badge/MATLAB-e16737?style=for-the-badge)](https://github.com/zanydruid6/RetinaLab)
[![Stars](https://img.shields.io/github/stars/zanydruid6/RetinaLab?style=for-the-badge)](https://github.com/zanydruid6/RetinaLab/stargazers)
[![Forks](https://img.shields.io/github/forks/zanydruid6/RetinaLab?style=for-the-badge)](https://github.com/zanydruid6/RetinaLab/forks)
[![Last commit](https://img.shields.io/github/last-commit/zanydruid6/RetinaLab?style=for-the-badge)](https://github.com/zanydruid6/RetinaLab/commits)
![Status](https://img.shields.io/badge/Status-Educational_%2F_Research-blue?style=for-the-badge)

[Repository](https://github.com/zanydruid6/RetinaLab)

</div>

---

## Overview

RetinaLab is a modern MATLAB application for retinal fundus image analysis. It provides vessel segmentation, optic disc and cup detection, lesion analysis, and clinical risk indicators through a clean dark-themed graphical user interface, with interactive coloured overlays and an exportable analysis report.

## Features

- **Vessel segmentation** using multi-scale enhancement and morphological cleaning.
- **Optic disc and cup detection** with automatic cup-to-disc ratio (CDR).
- **Microaneurysm and haemorrhage detection.**
- **Advanced metrics:** vessel tortuosity index, image quality score, central vs peripheral vessel density, lesion load index, and a RetinaLab composite score (combined biomarker).
- **Risk scores** for glaucoma and diabetic retinopathy.
- Interactive coloured overlays with opacity control (vessels, optic disc, cup, lesions).
- Real sample fundus images included.
- Exportable analysis report.

## Tech stack

| Layer | Technology |
|---|---|
| Language | MATLAB R2020b or newer (R2022a+ recommended) |
| Required toolbox | Image Processing Toolbox |
| Entry points | `START_HERE.m`, `RetinaLab.m` |

## How to run

The code is packaged in this repository as `RetinaLab_Flat.zip`:

```bash
git clone https://github.com/zanydruid6/RetinaLab.git
cd RetinaLab
# unzip RetinaLab_Flat.zip, then open the extracted folder in MATLAB
```

Then in MATLAB, from the extracted project folder:

```matlab
START_HERE
% or
RetinaLab
```

Click **Load Real Sample** or **Load Image**, then **Analyze All** to run the full pipeline. You can also run vessel segmentation, optic disc / cup detection, or lesion detection individually, toggle overlays with the checkboxes, and export the report plus overlay.

## Project structure (inside the zip)

```text
RetinaLab/
  START_HERE.m              easiest way to launch the app
  RetinaLab.m               main launcher
  mainGUI.m                 complete graphical user interface
  segmentVessels.m          vessel segmentation
  detectOpticDiscCup.m      optic disc, cup and CDR
  detectLesions.m           microaneurysm and haemorrhage detection
  advancedMetrics.m         advanced biomarkers
  assessRisk.m              risk score calculation
  preprocessFundus.m        image preprocessing
  generateReport.m          text report generator
  generateSampleFundus.m    synthetic image generator (optional)
  testCore.m                non-GUI test script
  fundus_normal_1.jpg       real sample image
  fundus_normal_2.jpg       real sample image
  samples_real/             additional sample images
```

Two real public-domain fundus photographs are included as samples.

---

## Author

**Hafizur Rahman Chowdhury** ([@zanydruid6](https://github.com/zanydruid6))

Medical Physics and Biomedical Instrumentation, Tampere University.

## Disclaimer

This project is for **educational and research use only**. It is not a medical device, is not clinically validated, and must not be used for clinical diagnosis, treatment planning, or patient-care decisions without independent verification by qualified professionals using commissioned, validated systems.
