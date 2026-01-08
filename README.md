# Seurat Handbook: A Beginner's Guide to Single-Cell Analysis

Welcome to the **Seurat Handbook**. This repository is designed for bioinformatics "white-belts" (beginners) who want to master single-cell RNA sequencing (scRNA-seq) analysis using the [Seurat](https://satijalab.org/seurat/) ecosystem.

Inspired by the [VLA-Handbook](https://github.com/sou350121/VLA-Handbook), this guide prioritizes **Mathematical First Principles** and **Theory** before jumping into the code.

---

## 🗺️ Learning Roadmap

```mermaid
graph TD
    A["Raw Count Matrix (Genes x Cells)"] --> B["Seurat Object Creation"]
    B --> C["Quality Control (QC) & Filtering"]
    C --> D["Normalization (Log-Scaling)"]
    D --> E["Feature Selection (HVGs)"]
    E --> F["Scaling & PCA"]
    F --> G["Clustering (SNN) & UMAP"]
    G --> H["Marker Identification (DE)"]
    H --> I["Cell Type Annotation"]
```

---

## 🧠 Core Theory (Mathematics First)

Understanding *why* we run a command is more important than memorizing the syntax.

| Module | Main Mathematical Idea | Status |
| :--- | :--- | :--- |
| **Normalization** | $Y_{i,j} = \ln(1 + \frac{X_{i,j}}{\sum X_j} \times 10^4)$ | [View Theory](./theory/normalization.md) |
| **PCA** | Eigenvectors of the Covariance Matrix | [View Theory](./theory/pca_umap.md) |
| **Clustering** | Louvain/Leiden Graph Partitioning | Pending |
| **DE Testing** | Wilcoxon Rank-Sum vs. Likelihood Ratio | Pending |

---

## 🛠️ Practical Tutorials

Step-by-step guides using real-world data.

1.  **[Understanding the Seurat Object](./tutorials/seurat_object_guide.md)**: What's inside the 'obj' variable?
2.  **[Getting Started: The PBMC 3k Walkthrough](./tutorials/pbmc3k_walkthrough.md)**: The "Hello World" of single-cell analysis.
3.  **Working with Clinical Data**: How to apply these methods to datasets like the ones in this workspace (`Revised_Analysis_v3`).

---

## 🤝 Resources

-   [Official Seurat Website](https://satijalab.org/seurat/)
-   [Satija Lab Tutorials](https://satijalab.org/seurat/articles/get_started.html)
-   [Single Cell Best Practices](https://www.singlecellbestpractices.org/)

---

## 🆕 What's New
-   **2026-01-08**: Initial handbook structure created.
-   **2026-01-08**: Added Mathematical Foundation for Normalization.
