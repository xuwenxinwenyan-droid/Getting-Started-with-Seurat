# Tutorial: PBMC 3k Guided Walkthrough

This tutorial follows the classic "Hello World" of Seurat: analyzing 2,700 Peripheral Blood Mononuclear Cells (PBMC).

## 1. Load Libraries and Data

```R
library(Seurat)
library(dplyr)

# Load the dataset (usually provided as a folder with 3 files: matrix.mtx, genes.tsv, barcodes.tsv)
pbmc.data <- Read10X(data.dir = "path/to/data/")

# Initialize the Seurat object
pbmc <- CreateSeuratObject(counts = pbmc.data, project = "pbmc3k", min.cells = 3, min.features = 200)
```

## 2. Quality Control (QC)

We filter out cells that are "dead" or "dying" (high mitochondrial content) or "multiplets" (too many genes).

```R
# Calculate percentage of mitochondrial reads
pbmc[["percent.mt"]] <- PercentageFeatureSet(pbmc, pattern = "^MT-")

# Visualize QC metrics
VlnPlot(pbmc, features = c("nFeature_RNA", "nCount_RNA", "percent.mt"), ncol = 3)

# Filter cells
pbmc <- subset(pbmc, subset = nFeature_RNA > 200 & nFeature_RNA < 2500 & percent.mt < 5)
```

## 3. Pre-processing

```R
# Normalization
pbmc <- NormalizeData(pbmc)

# Feature Selection (Identify highly variable genes)
pbmc <- FindVariableFeatures(pbmc, selection.method = "vst", nfeatures = 2000)

# Scaling (Shifting the mean to 0 and variance to 1)
all.genes <- rownames(pbmc)
pbmc <- ScaleData(pbmc, features = all.genes)
```

## 4. Dimension Reduction and Clustering

```R
# PCA
pbmc <- RunPCA(pbmc)

# Clustering
pbmc <- FindNeighbors(pbmc, dims = 1:10)
pbmc <- FindClusters(pbmc, resolution = 0.5)

# UMAP Visualization
pbmc <- RunUMAP(pbmc, dims = 1:10)
DimPlot(pbmc, reduction = "umap", label = TRUE)
```

## 5. Finding Markers (Differential Expression)

```R
# Find markers for every cluster compared to all remaining cells
pbmc.markers <- FindAllMarkers(pbmc, only.pos = TRUE, min.pct = 0.25, logfc.threshold = 0.25)

# Look at the top markers for cluster 1
head(pbmc.markers %>% filter(cluster == 1), n = 5)
```

---

## 💡 What's Next?
Now that you've identified clusters, the hard part begins: **Biological Annotation**. You need to look at the markers and decide if "Cluster 0" is a T-cell, B-cell, or Monocyte!
