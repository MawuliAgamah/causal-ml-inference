This repository contains my MSc dissertation project:  
**"Causal Machine Learning – Inferring the Effects of Public Policy through Machine Learning."**  

The project explores how **machine learning** and **artificial intelligence** can be applied to **causal inference (CI)** in econometrics. Using quasi-experimental data, we estimate the effect of interventions (e.g., training on wages) through **propensity score matching** and compare results against experimental benchmarks.

---

## 📌 Contents

- **notebooks/lalonde.ipynb**  
  Exploratory data analysis and ML-based propensity score estimation using:  
  - Logistic Regression  
  - Classification Tree  
  - Random Forest  
  - Gradient Boosted Trees (XGBoost)  
  - Artificial Neural Networks (via PyTorch + Skorch for grid search)  

- **notebooks/syntheticstudies.ipynb**  
  Simulated experimental vs. non-experimental datasets to test models under ideal conditions (large samples, balanced covariates).  

- **notebooks/ann_experiments/**  
  Standalone ANN implementations in raw PyTorch (note: loss instability issues, Skorch implementation used for final thesis results).  

- **R/matched_sample_analysis.R**  
  R script performing matching, stratification, and estimating the Average Treatment Effect (ATE).  

---

## 🛠️ Tech Stack
- Python (PyTorch, Skorch, scikit-learn, XGBoost, Pandas, NumPy)  
- R (MatchIt, survey)  
- Jupyter Notebooks  

---

## 🎯 Key Outcomes
- Demonstrated how **ML models** (trees, ensembles, ANNs) can improve propensity score estimation.  
- Applied **generative neural networks** to learn causal structures and represent them as DAGs.  
- Validated **non-experimental ML estimates** against experimental benchmarks, showing AI’s potential to strengthen policy evaluation.  
