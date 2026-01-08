# Theory: Dimension Reduction (PCA & UMAP)

## The Problem: The Curse of Dimensionality
A typical scRNA-seq dataset has ~20,000 genes. This means each cell is a point in a 20,000-dimensional space. Humans cannot visualize this, and most clustering algorithms struggle with such high dimensionality.

---

## 📐 Main Mathematical Idea: PCA (Linear Reduction)

**Principal Component Analysis (PCA)** finds new "axes" (Principal Components) that capture the maximum amount of variation in the data.

1.  **Feature Selection**: We first select the top ~2,000 "Highly Variable Genes" (HVGs).
2.  **Linear Combination**: Each PC is a weighted sum of these genes.
    -   $PC_1 = w_1(Gene_A) + w_2(Gene_B) + \dots$
3.  **Orthogonality**: Each PC is perpendicular to the others, ensuring they capture different types of information.

### Why do we use it?
It filters out "noise" and keeps the "signal" (the biological differences between cell types).

---

## 📐 Main Mathematical Idea: UMAP (Non-Linear Visualization)

While PCA is great for computation, it's not great for visualization. **UMAP (Uniform Manifold Approximation and Projection)** is used to squash the data into 2D or 3D.

-   **Topology**: UMAP tries to keep cells that are "neighbors" in high-dimensional space close together in 2D.
-   **Clustering**: It preserves the "local structure" (e.g., small differences between T-cell subtypes) better than older methods like t-SNE.

---

## 💻 Seurat Implementation

```R
# 1. Run PCA
pbmc <- RunPCA(pbmc, features = VariableFeatures(object = pbmc))

# 2. Determine 'Dimensionality' (How many PCs to keep?)
ElbowPlot(pbmc)

# 3. Run UMAP (usually on the first 10-30 PCs)
pbmc <- RunUMAP(pbmc, dims = 1:15)
```

---

## ⚠️ Warning
**Never cluster directly on UMAP coordinates.** UMAP is for visualization only. Clustering should be done on the PCA space (the PCs), as they represent the underlying mathematical signal more accurately.
