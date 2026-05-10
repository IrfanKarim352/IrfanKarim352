<!--
=============================================================================
  GitHub profile README for IrfanKarim352.
  Renders on https://github.com/IrfanKarim352
  Edit and push to the IrfanKarim352/IrfanKarim352 repository.
=============================================================================
-->

<h1 align="center">Irfan Karim</h1>
<p align="center"><i>Environment, Data, and AI</i></p>

<p align="center">
  Applied machine learning for environmental and infrastructure systems —<br>
  turning camera, sensor, and process data into decisions at municipal-scale wastewater plants.
</p>

<p align="center">
  <a href="https://irfankarim56.github.io/"><img alt="Personal site" src="https://img.shields.io/badge/Website-irfankarim56.github.io-2962ff?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/irfankarim5656"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Irfan_Karim-0a66c2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ik352@cornell.edu"><img alt="Email" src="https://img.shields.io/badge/Email-ik352%40cornell.edu-d44638?style=flat-square&logo=gmail&logoColor=white"></a>
  <img alt="Cornell" src="https://img.shields.io/badge/M.Sc.-Cornell_University-b31b1b?style=flat-square">
</p>

---

## About

I am a graduate student in **Environmental Engineering at Cornell University** (M.Sc. expected May 2026, minor in Data Analytics & AI), working in [Dr. April Gu's lab](https://www.engineering.cornell.edu/people/april-gu/) on machine vision and data analytics for wastewater process optimization. My current field study is at a major US municipal wastewater treatment utility, where I am building a computer-vision soft sensor for sludge-cake quality on belt filter presses, in collaboration with **Dr. Haydée De Clippeleir** (industry collaborator).

Before Cornell I was a Civil Engineer (BUET, 2018–2023), where my undergraduate thesis on the network-science of road vulnerability under flooding was awarded the BUET RISE grant and selected for full-paper submission to *Progress in Disaster Science* (Q1, IF 7.68).

This GitHub is where my **research-grade ML pipelines, statistical analyses, and reproducible data work** live.

---

## Featured project

> ### [SludgeVision](https://github.com/IrfanKarim352/wastewater-sludge-image-classification-cloud-gpus) &mdash; deep-learning soft sensor for sludge-cake quality
>
> A reproducible image-classification pipeline that benchmarks six modern CV architectures (FastViT, EfficientNet-V2, MobileNet-V3, EfficientFormerV2, DeepTEN-ResNet, Sparse-AE CNN) on a real industrial sensing problem at a partner wastewater treatment utility, with multi-seed statistics and Modal cloud-GPU orchestration.
>
> | What | Representative result |
> |---|---:|
> | Holdout macro-F1 (FastViT-S12) | **0.78** |
> | Too-Wet recall (the safety-critical class) | **0.81** |
> | Full 60-run sweep cost on Modal T4s | **~$3** |
> | CPU inference (Apple Silicon, batch 1) | **< 50 ms** |
>
> *Numbers are representative results from a private case-study dataset that is not distributed with the repository.*
>
> Includes pre-registered Friedman + Nemenyi + Holm-Bonferroni statistical protocol, ONNX/TorchScript export, three runtime modes (local / Colab / Modal), a public synthetic-data quickstart, and a CI leak-guard that blocks any private data from entering the repo.
>
> &nbsp;&nbsp;&nbsp;&nbsp;[**View the repo &rarr;**](https://github.com/IrfanKarim352/wastewater-sludge-image-classification-cloud-gpus)

---

## What I work on

**🌿 Environment.** Wastewater process engineering and resource recovery, with a focus on biosolids dewatering, polymer/conditioner optimisation, and the fluid-mechanics and microbiology that drive belt-filter-press performance. Field experience at a major US municipal wastewater utility. Adjacent interests: water quality, GIS-based hazard mapping, and climate resilience of infrastructure.

**📊 Data.** Process-data wrangling at municipal-utility scale (SCADA exports, lab assays, operator logs), time-series alignment across hourly / daily / weekly resolutions, statistical analysis with non-parametric tests (Friedman, Nemenyi, Wilcoxon, Holm-Bonferroni), bootstrap confidence intervals, mixed-effects sensitivity analysis, and exploratory + publication-quality visualisation in Python and R.

**🤖 AI.** Computer vision (CNN, ViT, hybrid; texture-encoding heads for material-surface problems), transfer learning with multi-seed evaluation, soft-label training (KL divergence on annotator-vote distributions), cloud-GPU orchestration on Modal, ONNX/TorchScript export for deployment, and reproducibility tooling (CI, leak-guards, model cards, pre-registered analysis protocols).

---

## Education

- **M.Sc., Environmental Engineering** &mdash; Cornell University, 2024–2026
  *Minor: Data Analytics & AI · Dept. of Biological and Environmental Engineering · Advisor: Dr. April Gu*
- **B.Sc., Civil Engineering** &mdash; Bangladesh University of Engineering and Technology (BUET), 2018–2023
  *Major: Environmental Engineering · Minor: Transportation Engineering*

---

## Tech stack

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square&logo=python&logoColor=white">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-ee4c2c?style=flat-square&logo=pytorch&logoColor=white">
  <img alt="timm" src="https://img.shields.io/badge/timm-models-444?style=flat-square">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-f7931e?style=flat-square&logo=scikitlearn&logoColor=white">
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white">
  <img alt="ONNX" src="https://img.shields.io/badge/ONNX-005ce6?style=flat-square&logo=onnx&logoColor=white">
  <img alt="Modal" src="https://img.shields.io/badge/Modal-cloud_GPU-7c3aed?style=flat-square">
  <img alt="R" src="https://img.shields.io/badge/R-statistics-276dc3?style=flat-square&logo=r&logoColor=white">
  <img alt="Matlab" src="https://img.shields.io/badge/MATLAB-0076a8?style=flat-square">
  <img alt="ArcGIS" src="https://img.shields.io/badge/ArcGIS_Pro-005ce6?style=flat-square">
  <img alt="SUMO" src="https://img.shields.io/badge/SUMO_(Dynamita)-process_modeling-2ea44f?style=flat-square">
  <img alt="LaTeX" src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/Git-f05032?style=flat-square&logo=git&logoColor=white">
</p>

Also fluent with: matplotlib / seaborn, GitHub Actions, pytest, ruff & black, Hugo, AutoCAD, ETABS, SAP2000.

---

## Selected work in progress

- **Investigating the factors affecting conditioner demand in wastewater sludge dewatering.** *Manuscript in preparation* (with A. Gu, H. De Clippeleir).
- **A computer-vision based decision support tool for real-time conditioner dosing optimisation in belt filter presses.** *Manuscript in preparation* (with A. Gu, H. De Clippeleir). Companion code: [SludgeVision](https://github.com/IrfanKarim352/wastewater-sludge-image-classification-cloud-gpus).
- **Multi-criteria assessment of road network vulnerability to flooding events.** *Selected for full-paper submission, Progress in Disaster Science* (Q1, IF 7.68); presented at IWFM, BUET, 2023.

---

## Beyond research

I taught the *Wastewater Process and Resource Recovery Technology* course (CEE 4565/6565) at Cornell as a TA, helping graduate students design a wastewater treatment plant for Ithaca and run SUMO process simulations. I speak French (DELF-B1), English (fluent), and Bengali (native), and I read across statistics, water engineering, and recent computer-vision literature for fun.

---

## Get in touch

| | |
|---|---|
| **Email** | [ik352@cornell.edu](mailto:ik352@cornell.edu) |
| **Personal site** | [irfankarim56.github.io](https://irfankarim56.github.io/) |
| **LinkedIn** | [linkedin.com/in/irfankarim5656](https://www.linkedin.com/in/irfankarim5656) |
| **Currently** | Open to applied-ML and research-engineering roles in environmental, water, climate, and infrastructure domains, starting Summer / Fall 2026. Reach out by email. |
