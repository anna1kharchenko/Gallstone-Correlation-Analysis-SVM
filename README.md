# Feature Correlation Analysis and SVM Classification for Gallstone Prediction


This project focuses on predicting gallstone disease using a clinical dataset characterized by a high feature-to-instance ratio [1]. The core of this work involves a **domain-driven dimensionality reduction** strategy to mitigate multicollinearity and improve the robustness of a Support Vector Machine (SVM) classifier.



# 1. Feature Correlation & Redundancy Analysis
To address the complexity of the 39-feature space, a correlation analysis was conducted. We identified several clusters of high multicollinearity (Pearson correlation |r| > 0.8).

![Correlation heatmap.](figures/correlation_heatmap.png "Correlation heatmap.")
**Figure 1:** Correlation heatmap, where |r| > 0.6.



## Strategic Feature Deletion (Reasoning)

To enhance **model interpretability** and **stability**, we applied **medical and logical reasoning** to prune the feature set, reducing it by **9 columns**.

---

### 1. Compositional Redundancy
| Removed Feature | Reason |
|-----------------|--------|
| **Total Body Fat Ratio (TBFR)** | Linearly dependent on Lean Mass (LM): `LM = 100% - TBFR` |
| **Total Body Water (TBW)** | Composite of Muscle Mass (MM) and Extracellular Water (ECW) |
| **Intracellular Water (ICW)** | Highly correlated with MM and approximately calculable from it |

---

### 2. Anthropometric Proxies
| Removed Feature | Reason |
|-----------------|--------|
| **Body Mass Index (BMI)** | Derived from Weight & Height (already included) |
| **Total Fat Content (TFC)** | Strong inverse relationship with Lean Mass (LM) |

---

### 3. Clinical Specificity
| Removed Feature | Reason |
|-----------------|--------|
| **Low-Density Lipoprotein (LDL)** | Replaced by Total Cholesterol (TC) for broader lipid profile context |
| **Aspartate Aminotransferase (AST)** | ALT retained; ALT is more specific for liver pathology |
| **Visceral Fat Rating (VFR)** | Derived from Visceral Fat Area (VFA) |

---

### 4. Metabolic Importance
| Removed Feature | Reason |
|-----------------|--------|
| **Bone Mass (BM)** | Less relevant for gallstone formation compared to MM |
| **Visceral Muscle Area (VMA)** | Redundant with Total Muscle Mass (MM) |


## 3. Support Vector Machine Classification

After reducing the feature space, we implemented a **Support Vector Classifier (SVC)**.

### Preprocessing
- Data was imputed using **IterativeImputer**.
- Normalized via **StandardScaler**.

### Optimization
- Used **GridSearchCV** to tune the **RBF kernel** hyperparameters.


## 4. Key Results

- By deleting **9 redundant columns** based on biological reasoning, we reduced noise in the dataset.  
- This approach helps the **SVM model** find a more **generalized decision boundary**, which is vital when working with a **limited number of instances**.

![Classification report.](./figures/classification-report.png "Classification report.")

**Figure 2:** Classification Report


![Confusion matrix.](./figures/confusion-matrix.png "Confusion matrix.")

**Figure 3:** Confusion matrix.

# References

[1] Esen, I., Arslan, H., Aktürk, S., Gülşen, M., Kültekin, N., & Özdemir, O. (2024). Gallstone [Dataset]. UCI Machine Learning Repository. https://doi.org/10.1097/md.0000000000037258.
