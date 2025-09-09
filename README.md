# Semantic Image Segmentation: From Classical Clustering to DeepSVG

## 📌 Project Overview
This project explores **semantic image segmentation** through a journey from classical clustering methods to advanced deep learning–based models.  

I started by studying traditional clustering algorithms:
- **K-Means**
- **Gaussian Mixture Models (GMM)**
- **Spectral Clustering**

Then, I developed a novel hybrid segmentation algorithm, **EM-IRC based Spectral Clustering**, which combines GMM with spectral clustering using a KL-divergence-based similarity refinement.

Building on this foundation, I explored **Spatially Variant GMM (SVGMM)**, an extension of GMM with pixel-wise priors. Finally, I integrated **deep learning** using the **U-Net** architecture with SVGMM to create a new model named **DeepSVG**, which achieved superior performance on real biomedical datasets.

---

## 🚀 Contributions
1. Implemented and compared classical clustering methods for image segmentation.
2. Proposed a **new segmentation algorithm: EM-IRC based Spectral Clustering**.
3. Studied and implemented **SVGMM (Spatially Variant Gaussian Mixture Model)**.
4. Integrated **U-Net with SVGMM** to propose **DeepSVG**, a deep learning–based hybrid segmentation model.
5. Achieved **better segmentation results than vanilla U-Net** on:
   - **Mitochondria dataset**
   - **MoNuSeg dataset**

---

## 🧩 Algorithms

### 🔹 1. EM-IRC Based Spectral Clustering
- Uses **EM-IRC** to estimate the number of Gaussian components.
- Computes similarities between GMM components using **symmetric KL divergence** (resistor average).
- Refines similarity matrix via a modified **Floyd–Warshall algorithm** to enhance block structure.
- Performs **spectral clustering** on improved matrix.
- Final clustering with **Fuzzy C-Means (FCM)** for soft assignments.

**Key Innovation:** Improved similarity computation leads to more robust spectral clustering and better segmentation.

---

### 🔹 2. SVGMM (Spatially Variant Gaussian Mixture Model)
- Unlike classical GMM, replaces global mixing coefficients ($\pi_k$) with **pixel-wise priors** ($\Pi_k(x)$).
- Allows segmentation to adapt to local structures.
- Iteratively optimizes $\Pi_k(x)$, $\mu_k$, and $\Sigma_k$ via modified EM.
- Classical GMM is a special case when $\Pi_k(x) \equiv \pi_k$.

**Key Advantage:** Captures spatial variations → more accurate segmentation.

---

### 🔹 3. DeepSVG (U-Net + SVGMM)
- Replaces the **pixel-wise E-step** of SVGMM with a **CNN (U-Net)**.
- U-Net predicts all responsibilities ($w_{xk}$) jointly for the full image.
- Standard **M-step** updates GMM parameters.
- Training is performed via gradient descent to minimize NLL.
- Can be trained on single images or entire datasets.

**Key Results:**
- Outperformed vanilla U-Net in segmentation accuracy.
- Achieved **better spatial consistency** and boundary precision on **Mitochondria** and **MoNuSeg** datasets.

---

## 📊 Results
- **Classical Models:** Provided baseline segmentations but struggled with complex boundaries.
- **EM-IRC Spectral Clustering:** Improved segmentation quality with refined similarity matrices.
- **SVGMM:** Better adaptability to local spatial variations.
- **DeepSVG:** Achieved **state-of-the-art level results** in comparison to vanilla U-Net.

---

## 📂 Repository Structure

```
├── algorithms/
│ ├── kmeans_segmentation.py
│ ├── gmm_segmentation.py
│ ├── spectral_clustering.py
│ ├── em_irc_spectral.py # EM-IRC based spectral clustering
│ ├── svgmm.py # Spatially Variant GMM
│ └── deepsvg.py # DeepSVG (U-Net + SVGMM)
├── datasets/
│ ├── mitochondria/
│ └── monuseg/
├── results/
│ ├── kmeans_examples/
│ ├── gmm_examples/
│ ├── em_irc_results/
│ └── deepsvg_results/
└── README.md
```

---

## 🛠️ Technologies Used
- **Python**
- **NumPy, SciPy, scikit-learn**
- **TensorFlow**
- **Matplotlib** (visualizations)

---


## ✍️ Author
**Debabrata Paul**   

---

