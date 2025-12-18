# 🩻 Medical Imaging Deep Learning Lab

**Implementation of advanced Deep Learning architectures for diagnostic imaging analysis.**
*Focus: From 2D X-Ray Classification to 3D Volumetric Tumor Segmentation (CT/MRI).*

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-2.0-ee4c2c?style=flat-square) ![Status](https://img.shields.io/badge/Focus-Oncology_%26_3D-green?style=flat-square)

## 🎯 Research Objectives
This repository documents the implementation of state-of-the-art pipelines for processing medical data formats (DICOM/NIfTI) and training diagnostic models.

### 1. Data Engineering (DICOM / NIfTI)
* **Ingestion:** Parsing DICOM headers and NIfTI volumes using `pydicom` and `nibabel`.
* **Preprocessing:** Hounsfield Unit normalization, Windowing, and Resampling for consistent anatomical scaling.

### 2. Pathology Classification & Interpretability
* **Project:** Pneumonia Detection from X-Ray images.
* **Interpretability:** Implementing **Grad-CAM** to visualize class activation maps, ensuring the model focuses on the lungs and not artifacts (Critical for clinical trust).

### 3. Cardiac Segmentation (MRI)
* **Project:** Atrium Segmentation and Cardiac Detection.
* **Technique:** Semantic segmentation on MRI sequences.

### 4. Oncology: 3D Tumor Segmentation (CT-Scans)
* **Core Focus:** Volumetric segmentation of **Lung** and **Liver** tumors.
* **Architecture:** Implementation of **3D U-Net** and V-Net variants.
* **Challenge:** Handling class imbalance (small tumors vs large organs) using Dice Loss and Focal Loss.
* **3D Handling:** Using **TorchIO** for efficient 3D data augmentation and patch-based training.

## 🛠️ Tech Stack
* **Deep Learning:** PyTorch, PyTorch-Lightning.
* **Medical IO:** Pydicom, Nibabel, SimpleITK.
* **3D Augmentation:** TorchIO.
* **Visualization:** Matplotlib, ITK-Snap.

---
*Disclaimer: This repository is based on the "Deep Learning with PyTorch for Medical Image Analysis" curriculum. Data used comes from open-source medical datasets (RSNA, MSD).*
