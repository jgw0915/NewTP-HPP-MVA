### New Taipei Housing Price Prediction (Multivariate Analysis Final Project)

**Summary**
This project builds an interpretable prediction model for New Taipei housing unit price using multivariate statistical analysis in Minitab. The workflow covers data filtering, numeric factorization, feature engineering, PCA-based dimensionality reduction, and linear regression models with and without district effects. The primary data source is the New Taipei City real estate transaction open data (ROC 114-11-20 = 2025-11-20).

**Data**
Source file: `不動產實價登錄資訊-買賣案件_Filter Data_sample2000_Numeric.csv`

Rows and columns:
- 2000 rows, 24 columns

Target variable:
- `rps22(單價元平方公尺)、` (unit price, TWD per square meter)

Key fields used in analysis:
- `district(鄉鎮市區)、` and `district(鄉鎮市區)_Numeric`
- `rps03(土地移轉總面積平方公尺)、`
- `成交時屋齡 (rps7 - rps14)` (transaction-time building age)
- `rps15(建物移轉總面積平方公尺)、`
- `rps16(建物現況格局-房)、`
- `rps17(建物現況格局-廳)、`
- `rps18(建物現況格局-衛)、`
- `rps24(車位移轉總面積平方公尺)、`
- `rps25(車位總價元)、`
- `rps28(主建物面積)、`
- `rps29(附屬建物面積)、`
- `rps30(陽台面積)、`
- PCA score columns: `PCA1`, `PCA2`, `PCA3`

**Preprocessing and Feature Engineering**
Based on the project slides and the Minitab project:
- Filtered out non-housing and non-owner-occupied用途 records.
- Converted binary Chinese labels to Boolean and factorized discrete Chinese categories.
- Normalized ROC dates to standard dates for time calculations.
- Defined building age as `成交日 - 建築完成日` (days).
- Missing or negative ages were set to `0` to avoid invalid values.

**Dimensionality Reduction (PCA)**
PCA was applied to the following structural variables in Minitab:
- `rps03`, `成交時屋齡`, `rps15`, `rps16`, `rps17`, `rps18`, `rps24`, `rps28`, `rps29`, `rps30`

Key PCA results from the slides:
- Scree plot elbow around PC2–PC3, with PC3 > 1 and PC4 < 1.
- Top 3 PCs retained; `PC1 + PC3 ≈ 64.6%` of variance.
- PCA scores are uncorrelated; correlation with unit price is weak.
- Outliers identified beyond threshold 4.284 (likely very large or special transactions).

Interpretation of components:
- `PCA1` (space scale): building transfer area, main building area, balcony area, room counts.
- `PCA2` (age & parking): negative loading on building age, positive on parking area.
- `PCA3` (land & accessory): land area and accessory building area.

**Regression Models**
Model 1: Linear regression using PCA scores only
- Response: `rps22(單價元平方公尺)、`
- Predictors: `PCA1`, `PCA2`, `PCA3`
- Equation (from slides): `單價 = 142333 − 2799*PCA1 + 7116*PCA2 + 2788*PCA3`
- Fit quality: `R² = 4.63%`, ANOVA `p < 0.001`, residuals heavy-tailed due to extreme high-price properties

Model 2: Linear regression with district categorical effect
- Response: `rps22(單價元平方公尺)、`
- Predictors: `PCA1`, `PCA2`, `PCA3`, `district(鄉鎮市區)、`
- Equation (from slides): `單價 = (district intercept) − 1689*PCA1 + 10331*PCA2 + 5316*PCA3`
- Fit quality: `R² = 43.07%` (about 10x improvement), `Adj R²` and `Pred R²` close, residuals more centered and evenly distributed

**Minitab Workflow (from `NewTP_HPP_Minitab.mpx`)**
Core analysis steps captured in the project file:
- Descriptive variance check: `OneVariance` on key numeric variables.
- Covariance and correlation matrices for key variables and PCA scores.
- PCA with scores saved to `C21`, `C22`, `C23` (mapped to `PCA1–PCA3`).
- PCA graphics: scree plot, score plot, loading plot, biplot, outlier plot.
- Regression with PCA scores (diagnostics: histogram, normal plot, fits, order plot).
- Regression with categorical district.
- Prediction example using `KPredictors` (example district: 淡水區).
- District-level summary: mean unit price by district; descriptive stats by district.
- Cross-validation configured in Minitab: `Cvtest 10 12345` (10-fold, seed 12345).

**Key Findings**
- District is the first-order determinant of unit price.
- Structural variables mainly explain within-district price differences.
- Linear, interpretable models offer practical value despite limits in accuracy.

**Future Work**
- More granular spatial features (e.g., finer geolocation).
- Nonlinear models (tree-based, ensemble, or other nonlinear regression).
- Incorporate time and market conditions.

**How to Reproduce**
1. Open `NewTP_HPP_Minitab.mpx` in Minitab.
2. Ensure the dataset `不動產實價登錄資訊-買賣案件_Filter Data_sample2000_Numeric.csv` is available.
3. Review the worksheet `Sheet1` and run stored analyses in order.

**Files**
- `NewTP_HPP_Minitab.mpx`: Minitab project containing PCA and regression analyses.
- `多變量分析Final Term Project_簡報＿新北市房價預測.pdf`: Presentation with methodology and results.
- `不動產實價登錄資訊-買賣案件_Filter Data_sample2000_Numeric.csv`: Numeric, cleaned sample dataset (2000 rows).

**Reference**
The slide deck cites a comparison study (Taipei hedonic regression, pseudo-R² 0.35–0.45). The referenced URL appears in the appendix: [亞洲房地產學會 2014 年會暨研討會，江穎慧助理教授，](https://report.ndc.gov.tw/ReportFront/PageSystem/reportFileDownload/C10302490/001)
