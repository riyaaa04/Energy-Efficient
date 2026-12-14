# Feature Importance Report: Heating vs. Cooling Drivers
**Case Study 35:** Energy-Efficient Building Design  
**Method:** Permutation Importance on 5-Fold Cross-Validated Random Forest (`02_Ensemble_Benchmark.ipynb`)

---

## 1. Linear vs. Ensemble Model Benchmark
- **Regularised Linear Models (Ridge, Lasso, Elastic Net):** Achieve strong baseline performance ($R^2 \approx 0.88\text{–}0.92$) and stabilize coefficients against multicollinearity, but cannot capture non-linear interactions (e.g., how `Glazing_Area` interacts with `Overall_Height` and `Relative_Compactness`).
- **Random Forest Regressor:** Captures non-linear thresholds and feature interactions, typically achieving $R^2 > 0.99$ for Heating Load and $R^2 > 0.96$ for Cooling Load, with substantially lower CV RMSE.

---

## 2. Permutation Importance Ranking (Heating vs. Cooling)
Permutation importance measures the drop in model $R^2$ when a single feature's values are randomly shuffled on the held-out test set.

| Rank | Heating Load (`Y1`) Drivers | Cooling Load (`Y2`) Drivers |
|---|---|---|
| **1** | `Relative_Compactness` / `Overall_Height` | `Relative_Compactness` / `Overall_Height` |
| **2** | `Surface_Area` / `Roof_Area` | `Surface_Area` / `Roof_Area` |
| **3** | `Glazing_Area` | `Glazing_Area` (larger relative impact than Heating) |
| **4** | `Wall_Area` | `Wall_Area` |
| **5** | `Glazing_Area_Distribution` | `Orientation` / `Glazing_Area_Distribution` |
| **6** | `Orientation` (minimal impact) | `Orientation` (slightly higher than Heating) |

---

## 3. Why Heating and Cooling Drivers Differ
1. **Envelope & Compactness Dominate Both, But Differently:**
   - **Heating Load** is primarily driven by **conductive heat loss** through the building envelope (`Surface_Area`, `Roof_Area`, `Relative_Compactness`, `Overall_Height`). Minimizing the surface-area-to-volume ratio directly reduces winter heat loss.
   - **Cooling Load** is driven by both **envelope heat gain** and **solar radiation** entering through windows.
2. **Glazing Area (`X7`) Plays a Stronger Role in Cooling:**
   - In winter (heating), windows lose heat via conduction, but also admit beneficial passive solar gain, partially offsetting the loss.
   - In summer (cooling), solar radiation through glazing acts as a direct internal heat source, forcing the HVAC system to work harder. Thus, `Glazing_Area` and `Glazing_Area_Distribution` carry higher relative importance for Cooling Load.
3. **Orientation (`X6`) & Glazing Distribution (`X8`):**
   - Orientation has near-zero impact on Heating Load in this dataset, whereas for Cooling Load, West/South glazing distributions increase peak afternoon solar heat gain.
