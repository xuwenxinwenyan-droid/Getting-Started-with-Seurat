# Beginner's Guide: Understanding the Seurat Object

As a beginner, the `Seurat Object` (often named `pbmc` or `obj` in code) can feel like a "black box". In R, it is actually a complex "S4 Object" that stores everything related to your analysis.

---

## 🏗️ The Internal Structure

Think of the Seurat Object as a **container** with several drawers:

### 1. The `assays` Drawer
This is where the actual data lives.
-   `obj@assays$RNA@counts`: The raw, un-normalized counts (integers).
-   `obj@assays$RNA@data`: The normalized data (log-transformed).
-   `obj@assays$RNA@scale.data`: The scaled data (Z-scores) used for PCA.

### 2. The `meta.data` Drawer
This is a table where each row is a **cell** and each column is an **attribute**.
-   Common columns: `nCount_RNA` (total reads), `nFeature_RNA` (unique genes), `percent.mt`.
-   **Crucial Command**: `View(obj@meta.data)` or `head(obj@meta.data)`.
-   You can add your own metadata: `obj$sample_name <- "Patient_A"`.

### 3. The `reductions` Drawer
This stores the coordinates for PCA, UMAP, or t-SNE.
-   `obj@reductions$pca`: The PCA cell embeddings and gene loadings.
-   `obj@reductions$umap`: The 2D coordinates used for plotting.

---

## 🔍 How to Peek Inside

You don't need to know every technical detail, but these commands will save you hours of frustration:

```R
# 1. What are the names of the cells?
Cells(obj)

# 2. What are the names of the genes?
rownames(obj)

# 3. How many clusters do I have?
levels(obj)

# 4. What is the current "active" identity of the cells?
# (By default, this is the cluster ID)
Idents(obj)

# 5. Change the identity to something else (e.g., sample name)
Idents(obj) <- "sample_name"
```

---

## 💡 The "Active Assay" Concept
A Seurat object can have multiple assays (e.g., `RNA`, `SCT`, `integrated`). Only one is "Active" at a time. If you run a command and it looks wrong, check which assay you are using!

```R
DefaultAssay(obj) <- "RNA"
```
