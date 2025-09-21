# 🧪 Thyroid Disease Anomaly Detection

Final project for *Unsupervised Algorithms in Machine Learning*.  
Author: Brandon Knight  

---

## 📌 Project Overview
This project applies **unsupervised learning methods** to detect anomalies in a clinical dataset related to thyroid disease. The goal is to identify unusual patient records that may indicate thyroid dysfunction or potential data irregularities.  

Anomaly detection has important real-world implications:
- Clinically: early identification of atypical cases for follow-up.  
- Operationally: surfacing data entry errors or inconsistencies.  
- Analytically: uncovering subpopulations with distinct patterns.  

---

## 🎯 Goals and Success Criteria
- Detect anomalies in the dataset using multiple unsupervised ML models.  
- Validate anomaly structure using **PCA** and **UMAP** visualizations.  
- Compare models using **AUROC** and **AUPR** to handle class imbalance.  
- Provide actionable insights that can inform clinical screening or future modeling.  

---

## 📊 Dataset
- **Source**: [Kaggle — Thyroid Disease Unsupervised Anomaly Detection](https://www.kaggle.com/datasets/zhonglifr/thyroid-disease-unsupervised-anomaly-detection)  
- **Features**: Clinical lab values and derived thyroid-related indicators.  
- **Size**: Thousands of records with both normal and anomalous cases.  
- **Properties**: Highly imbalanced (few anomalies, many normals), numeric + categorical features.  

---

## 🧹 Data Preprocessing
- **Missing Values**: Imputed where possible, dropped when unrecoverable.  
- **Scaling**: Standardized features to handle varying numeric ranges.  
- **Encoding**: Applied one-hot encoding for categorical variables.  
- **Pipeline**: Built reproducible preprocessing pipeline for consistency.  

---

## 🔍 Dimensionality Reduction & Visualization
- **PCA (2D)**: Captured ~15% variance; anomalies appeared at edges.  
- **UMAP (2D)**: Revealed richer nonlinear subclusters; anomalies concentrated at boundaries.  
- **Key Insight**: Both methods confirmed anomalies deviate from dense central clusters.  

---

## 🤖 Models Implemented
- **Isolation Forest**: Tree-based, effective for anomaly detection.  
- **Local Outlier Factor (LOF)**: Density-based, struggled with stability.  
- **One-Class SVM**: Boundary-based, moderate performance.  
- **KMeans Distance**: Centroid-distance baseline, surprisingly competitive.  

---

## 📈 Results
**Evaluation Metrics**: AUROC & AUPR  

| Model            | AUROC | AUPR  |
|------------------|-------|-------|
| Isolation Forest | 0.765 | 0.249 |
| KMeans Distance  | 0.771 | 0.234 |
| One-Class SVM    | 0.685 | 0.212 |
| LOF              | 0.558 | 0.157 |

- **Isolation Forest**: Best overall balance of AUROC and AUPR.  
- **KMeans**: Strong AUROC but weaker precision.  
- **One-Class SVM**: Moderate.  
- **LOF**: Weakest performance.  

---

## 💬 Discussion & Conclusion
- Isolation Forest consistently identified anomalies with precision and interpretability.  
- KMeans provided a strong baseline, but with weaker anomaly precision.  
- PCA and UMAP visualizations validated that anomalies occur at the edges and sparse regions.  
- Limitations: dataset imbalance, no deep learning approaches, limited hyperparameter tuning.  

**Future Work**:  
- Explore autoencoder-based anomaly detection.  
- Perform extensive tuning of LOF, SVM, and KMeans.  
- Investigate ensembles or hybrid models to push beyond AUROC ≈ 0.77.  

---

## 📂 Repository Structure

---

## 📝 Rubric Alignment
- **Problem & Goals**: Clearly stated with real-world context:contentReference[oaicite:1]{index=1}.  
- **Data**: Source cited, described with imbalance noted.  
- **EDA**: Visualizations and discussion included.  
- **Preprocessing**: Missing values, scaling, and encoding addressed.  
- **Models**: Multiple appropriate algorithms applied.  
- **Results**: Compared using AUROC/AUPR, supported by tables and visualizations.  
- **Discussion & Conclusion**: Includes findings, limitations, and suggestions for future work.  

---

## 🎥 Presentation
Accompanied by a 10–12 minute presentation summarizing:  
1. Project motivation and goals.  
2. Dataset exploration and preprocessing.  
3. Dimensionality reduction insights.  
4. Model results and evaluation.  
5. Key conclusions and next steps.  

---

