# Hyper-Local Vector Control

**Physics-Aware Edge Vision Architecture for Detecting Cryptic Urban Water Reservoirs**

---

## Overview

This repository contains the research paper and supporting materials for **Hyper-Local Vector Control**, a proposed computer vision system designed to identify cryptic stagnant water reservoirs in dense urban environments using **physics-aware, edge-deployed perception**.

The work addresses a key limitation of existing UAV-based vector surveillance systems: the inability of RGB vision to reliably detect transparent and specular water surfaces that serve as breeding sites for *Aedes* mosquitoes. Instead of relying on appearance-based cues, the proposed architecture leverages **polarimetric imaging**, **semantic segmentation**, and **edge computing** to enable privacy-preserving, scalable vector control.

This repository is maintained as part of a research submission and internship application to the **National University of Singapore (NUS)**.

---

## Problem Motivation

Urban dengue control faces several challenges:
- Breeding sites are often **cryptic and inaccessible** (e.g., roof gutters, drains, structural depressions)
- Manual inspections are **labor-intensive, invasive, and slow**
- RGB-based aerial vision struggles with **transparent, reflective water surfaces**
- Privacy concerns limit large-scale visual surveillance

This work explores how **optical physics** and **edge AI** can be combined to address these issues in a principled and deployable manner.

---

## Proposed Approach

The paper presents a **system architecture and feasibility study** with the following key components:

- **Polarimetric Imaging**
  - Exploits physical polarization signatures of water
  - Robust to transparency, color variation, and specular glare

- **Transformer-Based Semantic Segmentation**
  - Uses a lightweight SegFormer-B0 model
  - Enables pixel-level detection of amorphous water regions

- **Edge Deployment**
  - Designed for NVIDIA Jetson-class embedded platforms
  - All inference performed onboard UAVs

- **Privacy-by-Design**
  - No video storage or transmission
  - Only geospatial metadata is retained

- **Simulation-Driven Data Generation**
  - Synthetic data generated using Unreal Engine 5 and AirSim
  - Domain randomization to improve generalization

---

## Repository Contents
.
├── AI for Dengue Vector Control.pdf # Research paper (IEEE conference format)
└── README.md # Project overview (this file)

yaml
Copy code

At this stage, the repository focuses on **research documentation and system design**. Code and experimental artifacts are planned for future work.

---

## Research Scope

- This is a **design and feasibility paper**, not an experimental benchmark study.
- No full system prototype or field deployment has been implemented yet.
- The work formalizes:
  - Biological constraints of vector breeding
  - Optical physics of polarimetric water detection
  - Architectural trade-offs for edge deployment
  - Ethical and regulatory considerations

Empirical validation and real-world deployment are explicitly identified as future directions.

---

## Ethical Considerations

The proposed system is designed to minimize privacy intrusion:
- All perception is performed onboard the UAV
- Raw imagery is discarded immediately after inference
- Outputs are limited to non-identifiable, task-relevant metadata

This aligns with modern data protection principles and public health deployment requirements.

---

## Intended Audience

This repository is intended for:
- Academic reviewers
- Research supervisors
- Internship and PhD selection committees
- Public health AI researchers
- UAV and edge AI practitioners

---

## Citation

If you reference this work, please cite the paper directly.  
A BibTeX entry can be added upon request.

---

## Author

**Jeevananthan S.**  
Department of Computer Science and Engineering  
Jain University, India  

---

## Status

🟡 **Research paper – architecture & feasibility stage**  
🟢 Actively maintained and open for further development

---

## License

This repository is shared for academic and research purposes only.  
All rights reserved by the author.
