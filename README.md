Project NameRetinaLab — Advanced Retinal Fundus Image AnalysisFile locationText/home/workdir/artifacts/RetinaLab_GitHub/README.mdUpdated zip for GitHubText/home/workdir/artifacts/RetinaLab_GitHub.zipHere is the full README content:Markdown# RetinaLab — Advanced Retinal Fundus Image Analysis

![MATLAB](https://img.shields.io/badge/MATLAB-R2020b+-orange.svg)
![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Status](https://img.shields.io/badge/Status-Educational-green.svg)

**RetinaLab** is a modern MATLAB application for retinal fundus image analysis.  
It provides vessel segmentation, optic disc and cup detection, lesion analysis, and clinical risk indicators through a clean dark-themed graphical user interface.

> **Disclaimer**  
> This is an educational and research prototype only.  
> It is **not** a medical device and must **not** be used for clinical diagnosis or treatment decisions.

---

## Features

- **Vessel Segmentation** using multi-scale enhancement and morphological cleaning
- **Optic Disc & Cup Detection** with automatic Cup-to-Disc Ratio (CDR)
- **Microaneurysm and Hemorrhage Detection**
- **Advanced Metrics**
  - Vessel Tortuosity Index
  - Image Quality Score
  - Central vs Peripheral vessel density
  - Lesion Load Index
  - RetinaLab Composite Score (unique combined biomarker)
- **Risk Scores** for Glaucoma and Diabetic Retinopathy
- Interactive colored overlays with opacity control
- Real sample fundus images included
- Exportable analysis report

---

## Requirements

- MATLAB R2020b or newer (recommended R2022a+)
- Image Processing Toolbox

---

## Quick Start

1. Clone or download this repository
2. Open MATLAB
3. Navigate into the project folder
4. Run one of the following:

```matlab
START_HEREorMatlabRetinaLab
Click Load Real Sample or Load Image...
Click ▶ Analyze All
Project StructureTextRetinaLab/
├── START_HERE.m              % Easiest way to launch the app
├── RetinaLab.m               % Main launcher
├── mainGUI.m                 % Complete graphical user interface
├── advancedMetrics.m         % Unique advanced biomarkers
├── assessRisk.m              % Risk score calculation
├── detectLesions.m           % Microaneurysm & hemorrhage detection
├── detectOpticDiscCup.m      % Optic disc, cup and CDR
├── generateReport.m          % Text report generator
├── generateSampleFundus.m    % Synthetic image generator (optional)
├── preprocessFundus.m        % Image preprocessing
├── segmentVessels.m          % Vessel segmentation
├── testCore.m                % Non-GUI test script
├── fundus_normal_1.jpg       % Real sample image
├── fundus_normal_2.jpg       % Real sample image
└── samples_real/             % Additional sample imagesHow to Use

ButtonActionLoad Image...Open your own fundus photographLoad Real SampleLoad included real fundus images▶ Analyze AllRun the full analysis pipelineSegment VesselsRun vessel segmentation onlyDetect Optic Disc / CupDetect disc, cup and compute CDRDetect LesionsDetect microaneurysms and hemorrhagesExport Report + OverlaySave results and reportUse the checkboxes on the left panel to show or hide overlays (vessels, optic disc, cup, lesions).Sample ImagesTwo real public-domain fundus photographs are included:
fundus_normal_1.jpg
fundus_normal_2.jpg
You can also load any of your own fundus images (JPG, PNG, or TIF).LicenseThis project is released under the MIT License.AuthorEducational MATLAB project for medical image analysis.
