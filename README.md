# Hemoglobin Levels in Australian Athletes

**Relationships with blood measurements, body characteristics, sex and sport**

Term project for STAT 411 (Statistical Data Mining), Fall 2026.
Ahmet Doğan

The project uses data on 202 athletes from the Australian Institute of Sport (AIS). It studies how far their hemoglobin concentration can be explained and predicted from their blood measurements, body characteristics, sex and sport.

![Test error of all models](figures/fig_test_comparison.png)

## Questions and results

| Question | Result |
|---|---|
| **RQ1.** Do hemoglobin levels differ by sex and by sport? | Yes. Men have 1.99 g/dL more hemoglobin than women on average (95% CI 1.74 to 2.25, Welch t-test p < 0.0001). Sports differ too, even after adjusting for sex: F(9, 191) = 5.83, permutation p = 0.0002. Tested within each sex, the sports differ among women (p < 0.0001) but not significantly among men (p = 0.30). |
| **RQ2.** Do the differences between sports remain after sex, height, weight and body composition are taken into account? | Yes. Sport is still significant: F(9, 188) = 3.81, p = 0.0002, partial eta² = 0.154. |
| **RQ3.** How much do the other blood measurements improve the predictions of models that use only body measurements, sex and sport? | They halve the test error of linear regression: the RMSE falls from 0.992 to 0.497 g/dL (95% bootstrap CI of the difference: -0.722 to -0.266). The gain comes from hematocrit and red blood cell count. Without these two and the cell volume (MCV) derived from them, the RMSE is 1.007. |

## Methods

1. **Missing data.** The original data are complete, so 7% of the cells were deleted completely at random, as the course requires. Little's MCAR test, k-NN and MICE imputation, and checks of the imputed values.
2. **Group differences.** Welch t-test, classical and Welch ANOVA, Kruskal-Wallis, Tukey, Games-Howell and Dunn comparisons, a permutation test within sex.
3. **Variable selection and dimension reduction.** Filter rules, stepwise selection with BIC and AIC, Lasso; PCA, t-SNE and UMAP.
4. **Inference models.** Nested linear regressions with assumption checks, robust (HC3) tests and influence diagnostics.
5. **Prediction models.** Linear regression, principal component regression, Ridge, Lasso and Elastic Net. They are compared with repeated 10-fold cross-validation and on a test set of 41 athletes. The imputation is learned again inside every fold and never sees the target, so there is no leakage.

## Files

```
Stat_411_Project.ipynb   all code, with outputs
requirements.txt         package versions
data/ais.csv             raw data
outputs/                 tables that one step writes and later steps read
figures/                 figures of the analysis
figures/report/          figures of the report
```

## How to run

```
pip install -r requirements.txt
jupyter notebook Stat_411_Project.ipynb
```

Then run all cells from top to bottom. The full run takes a few minutes. On Google Colab, upload the folder to Drive and run these lines in a new cell first (change the path if your folder has another name):

```python
from google.colab import drive
drive.mount("/content/drive")
%cd /content/drive/MyDrive/411_Project_EN
!pip install umap-learn
```

All random steps use the seed 411. The UMAP results in Step 5C can still differ slightly between computers, because they depend on the type of processor. The saved outputs correspond to a Google Colab machine.

## Limitations

- The data are observational, so the results describe associations, not causes.
- Each missing value is filled once (single imputation), so the standard errors in Steps 4 and 6A tend to be too small.
- The test set has only 41 athletes, so the confidence intervals of the test errors are wide.
- Hematocrit, red blood cell count and hemoglobin all reflect the amount of red blood cells. A large gain from the first two is therefore expected.

## Data

202 athletes and 13 variables. The target is `hg`.

| Variable | Meaning | Unit |
|---|---|---|
| `hg` | hemoglobin concentration | g/dL |
| `rcc` | red blood cell count | 10¹²/L |
| `wcc` | white blood cell count | 10⁹/L |
| `hc` | hematocrit | % |
| `ferr` | plasma ferritin | ng/mL |
| `bmi` | body mass index | kg/m² |
| `ssf` | sum of skinfolds | mm |
| `pcBfat` | body fat percentage | % |
| `lbm` | lean body mass | kg |
| `ht` | height | cm |
| `wt` | weight | kg |
| `sex` | f (female), m (male) | |
| `sport` | 10 sports | |

The `ais` data set of the R package [DAAG](https://cran.r-project.org/package=DAAG), taken from the [Rdatasets](https://vincentarelbundock.github.io/Rdatasets/) collection. Original study:

> Telford, R. D. and Cunningham, R. B. (1991). Sex, sport and body-size dependency of hematology in highly trained athletes. *Medicine and Science in Sports and Exercise*, 23, 788-794.
