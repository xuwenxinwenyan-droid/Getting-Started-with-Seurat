# Theory: Normalization

## The Goal
In scRNA-seq, different cells have different "sequencing depths" (total counts). A cell with 10,000 total reads will naturally have higher counts for every gene than a cell with 1,000 reads, even if their biological state is identical.

**Normalization** removes these technical artifacts so we can compare gene expression across cells.

---

## 📐 Main Mathematical Idea: Log-Normalization

Seurat's default method (`LogNormalize`) follows this formula for gene $i$ in cell $j$:

\[ Y_{i,j} = \ln \left( 1 + \frac{X_{i,j}}{\text{Total Counts in Cell } j} \times 10,000 \right) \]

### Why this formula?
1.  **Scaling (The Fraction)**: $\frac{X_{i,j}}{\text{Total Counts}}$ converts raw counts to "proportions".
2.  **The Multiplier ($10^4$)**: We multiply by 10,000 (standard "scale factor") to make the numbers easier to work with (similar to "counts per ten thousand").
3.  **The $+1$**: We add 1 because $\ln(0)$ is undefined. This ensures that a 0 count remains 0 after transformation.
4.  **The Log ($\ln$)**: Log transformation reduces the "skewness" of the data. It compresses the range of highly expressed genes, ensuring that a few "super-genes" don't dominate the entire analysis.

---

## 💻 Seurat Implementation

```R
# Standard command
pbmc <- NormalizeData(pbmc, normalization.method = "LogNormalize", scale.factor = 10000)
```

---

## 💡 Pro Tip for Beginners
If you see `SCTransform` in newer tutorials, that is a more advanced normalization method that uses **Regularized Negative Binomial Regression**. It is often better for complex datasets but requires more computational power. Start with `LogNormalize` to understand the basics!
