# Project Documentation

**Course:** Foundation of AI, ML and Data Science & Machine Learning and Model Building  
**Case Study No.:** 35  
**Topic Name:** Energy-Efficient Building Design: Predicting Heating and Cooling Loads  
**Student Name:** Riya Singh  
**Roll Number:** 26  
**GitHub Repository:** `[Paste GitHub Repository URL Here]`  
**Deployed Live Link:** `[Paste Deployed URL Here]`  

---

## 1. Project Overview & Problem Statement
An architecture firm needs to estimate a building's **Heating Load (`Y1`)** and **Cooling Load (`Y2`)** early in the schematic design stage, before running expensive physics-based energy simulations.

The main technical challenge is **severe multicollinearity** among the building's geometric features (`Surface_Area`, `Wall_Area`, `Roof_Area`, `Relative_Compactness`, `Overall_Height`). Standard Ordinary Least Squares (OLS) regression becomes unstable under multicollinearity, producing inflated coefficient variances and misleading feature weights.

### Objectives
1. **Correlation & VIF Analysis:** Identify multicollinear features using a correlation heatmap and Variance Inflation Factor (VIF).
2. **Regularisation:** Compare OLS, Ridge ($L_2$), Lasso ($L_1$), and Elastic Net ($L_1 + L_2$), and plot coefficient paths as $\alpha$ varies.
3. **Two-Target Modeling:** Model Heating Load and Cooling Load separately and explain why their physical drivers differ.
4. **Ensemble Benchmark:** Benchmark regularised linear models against **Random Forest** using 5-fold cross-validation.
5. **Interpretability & Design Guidance:** Use **Permutation Importance** to rank design features and translate insights into an **Architect Brief**.

---

## 2. Dataset Description
**Source:** UCI Machine Learning Repository — *Energy Efficiency Dataset* (`ENB2012_data.xlsx`)  
**Size:** 768 simulated building shapes, 8 input features, 2 continuous targets.

| Feature | Description |
|---|---|
| `X1` (`Relative_Compactness`) | Ratio of building volume to surface area (0.62 – 0.98) |
| `X2` (`Surface_Area`) | Total exterior surface area in m² (514.5 – 808.5) |
| `X3` (`Wall_Area`) | Total wall area in m² (245.0 – 416.5) |
| `X4` (`Roof_Area`) | Roof area in m² (110.25 – 220.5) |
| `X5` (`Overall_Height`) | Building height: 3.5 m (1-story) or 7.0 m (2-story) |
| `X6` (`Orientation`) | Cardinal orientation (2: North, 3: East, 4: South, 5: West) |
| `X7` (`Glazing_Area`) | Window-to-floor ratio (0%, 10%, 25%, 40%) |
| `X8` (`Glazing_Area_Distribution`) | Window placement (0: Uniform, 1: North, 2: East, 3: South, 4: West) |
| `Y1` (`Heating_Load`) | **Target 1:** Heating energy demand (kWh/m²) |
| `Y2` (`Cooling_Load`) | **Target 2:** Cooling energy demand (kWh/m²) |

---

## 3. How the Project Works (Step-by-Step Process)

### Step 1: Data Ingestion & Preprocessing
- The notebooks fetch `ENB2012_data.xlsx` directly from the UCI repository.
- Data is split 80% training / 20% testing (`random_state=42`).
- Features are standardized with `StandardScaler` **after** splitting (and inside `make_pipeline` during 5-fold CV) to prevent data leakage.

### Step 2: Multicollinearity Diagnosis
- **Exact Identity:** $\text{Surface Area} = 2 \times \text{Roof Area} + \text{Wall Area}$.
- **Correlation Heatmap:** Reveals $r \approx -0.99$ between `Relative_Compactness` and `Surface_Area`, and $r \approx -0.97$ between `Roof_Area` and `Overall_Height`.
- **VIF Table:** Geometry features exhibit $\text{VIF} > 100$ (severe multicollinearity), making $(X^T X)^{-1}$ nearly singular in OLS.

### Step 3: Regularised Linear Models (`01_Regularisation_Models.ipynb`)
- **OLS:** Unregularised baseline; coefficients are unstable.
- **Ridge ($L_2$):** Shrinks correlated geometry coefficients together smoothly.
- **Lasso ($L_1$):** Performs automatic feature selection by driving redundant geometry coefficients to **0** as $\alpha$ increases.
- **Elastic Net:** Combines Ridge's grouping effect with Lasso's sparsity.
- **Coefficient Paths:** Plotted across $\alpha \in [10^{-3}, 10^{3}]$ to visualize shrinkage and feature selection.

### Step 4: Ensemble Benchmark & Interpretability (`02_Ensemble_Benchmark.ipynb`)
- **5-Fold Cross-Validation:** Compares `RidgeCV`, `LassoCV`, `ElasticNetCV` ($R^2 \approx 0.88\text{–}0.92$) against `RandomForestRegressor(n_estimators=300)` ($R^2 > 0.96\text{–}0.99$).
- **Permutation Importance:** Measures the drop in test-set $R^2$ when each feature is shuffled (`n_repeats=30`).
  - **Heating Load (`Y1`)** is driven by **conductive envelope loss** (`Relative_Compactness`, `Overall_Height`, `Surface_Area`).
  - **Cooling Load (`Y2`)** is driven by envelope gain **plus solar radiation**, giving `Glazing_Area` and `Glazing_Area_Distribution` higher relative importance.

### Step 5: Interactive Web Prototype (`index.html`)
- A standalone HTML/CSS/JavaScript web application allowing architects to adjust all 8 design parameters via sliders/dropdowns and view real-time Heating Load, Cooling Load, and tailored design recommendations.

---

## 4. Repository Structure & Deliverables
- `01_Regularisation_Models.ipynb` — EDA, VIF, OLS/Ridge/Lasso/Elastic Net, and coefficient-path plots.
- `02_Ensemble_Benchmark.ipynb` — 5-fold CV Random Forest benchmark and Permutation Importance.
- `Correlation_Report.md` — Correlation heatmap analysis and VIF table.
- `Importance_Report.md` — Heating vs. Cooling driver comparison.
- `Architect_Brief.md` — One-page early-stage design recommendations for architects.
- `index.html` — Interactive Early-Stage Building Energy Estimator UI.
- `Presentation.html` — 7-slide browser presentation.
- `Project_Report_Riya_Singh_Roll26.html` — Print-ready PDF project report.
