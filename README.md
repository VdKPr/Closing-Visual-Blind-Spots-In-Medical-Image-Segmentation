# Closing-Visual-Blind-Spots-In-Medical-Image-Segmentation
Official PyTorch implementation of 'Closing the Visual Blind Spot.' A robust 2.5D U-Net for glioma segmentation that uses Hard-Negative Mining and Intensity Augmentation to recover 'ghost tumor' failures (Dice 0.0 → 0.93).


[![Paper](https://img.shields.io/badge/Paper-IEEE-blue)](link-to-your-pdf-if-hosted)
[![Demo](https://img.shields.io/badge/Video-Demo-red)]([YOUR_VIDEO_LINK_HERE](https://drive.google.com/file/d/15biEQagiPRR3k8ahdx4DxmIER-LoK_7q/view?usp=drive_link))

## 🔍 Abstract
Deep learning models often fail on "Ghost Tumors" (non-enhancing lesions) in MRI scans. This project implements a **2.5D Thick-Slice U-Net** with **Hard-Negative Mining** to fix these blind spots, improving worst-case Dice scores from 0.0 to 0.93 on the BraTS 2020 dataset.

## 🎥 Project Demo
[Link to presentation video](https://drive.google.com/file/d/15biEQagiPRR3k8ahdx4DxmIER-LoK_7q/view?usp=drive_link)

## 📊 Key Results
| Case ID | Baseline Dice | Robust Model Dice | Result |
| :--- | :--- | :--- | :--- |
| **Case 298** | 0.00 | **0.93** | ✅ Recovered |
| **Case 070** | 0.00 | **0.78** | ✅ Recovered |

![Recovered Ghost Tumor]([path/to/BraTS20_Training_298_panel.png](https://drive.google.com/file/d/1kg6V1oFrW3O2UR9AkpcvaJat99hDzjQ_/view?usp=drive_link))

## 🛠️ Methodology
1. **Hard-Negative Mining:** Oversampling failure cases (10x weights).
2. **Intensity Invariance:** Aggressive brightness/contrast augmentation.
3. **2.5D Architecture:** Stacking 5 slices for volumetric context.

## 🚀 Usage
1. Clone the repo.
2. Run `01_train_baseline_afterlife.ipynb` to train.
3. Run `02_infer_eval.ipynb` to evaluate.
4. 4. Run `03_postproc_ablation.ipynb` to run post-processing ablation studies (optional).
5. Run `04_figures_report.ipynb` to generate the visual panels and figures used in the report.
