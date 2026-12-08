<div align="center">

  <h1><strong>ATN vs. Machine‑Learned Plasma Biomarker Phenotypes</strong></h1>
  <h3><strong>Reproducible Analysis Pipeline for Comparing ATN Classification and Data‑Driven Clustering in a Population‑Based Cohort</strong></h3>

  <p>
    <img src="https://img.shields.io/badge/Made%20with-R-276DC3.svg">
    <img src="https://img.shields.io/badge/TensorFlow-2.x-orange.svg">
    <img src="https://img.shields.io/badge/Data-HRS%202016-blue.svg">
    <img src="https://img.shields.io/badge/Open%20Science-Reproducible-green.svg">
  </p>

</div>

---

Do data-driven groupings of four plasma biomarkers find the same Alzheimer's subtypes as the standard ATN framework? This repository holds the full analysis behind the preprint *ATN Classification and Machine-Learned Plasma Biomarker Phenotypes Reveal Distinct Alzheimer's Pathology in a Population-Based Cohort*, using **4,465 participants** of the Health and Retirement Study (HRS) 2016 Venous Blood Study.

## The problem

Alzheimer's research sorts people with the ATN framework: amyloid (A), tau (T) and neurodegeneration (N), each called positive or negative from a cutoff. Plasma tests make ATN cheap enough for population studies, but binary cutoffs throw away information and were set in clinic samples on other assays. Nobody had checked, in a national cohort, whether the groups that emerge from the biomarker data themselves line up with ATN, or whether they capture something ATN misses.

## What I built

One R Markdown pipeline (`Code/ATN_vs_ML_Plasma_Biomarkers.Rmd`) that:

1. **Classifies everyone into ATN profiles** from Aβ42/40, pTau181 and NfL, with GFAP as a fourth marker, and tests how many people change class when cutoffs move.
2. **Finds data-driven phenotypes** four ways: k-means (k chosen with the elbow, silhouette and NbClust), Gaussian mixture models, fuzzy k-means, and a variational autoencoder compared with PCA.
3. **Measures agreement** between ATN and each data-driven grouping (adjusted Rand index, normalised mutual information).
4. **Tests what each grouping is worth**: dementia discrimination (ROC with a covariates-only baseline, held-out test set, calibration and decision curves), change in cognition from 2016 to 2020 and from 2018 to 2020, and performance by race and sex.
5. **Checks robustness**: bootstrap and seed stability, k = 3 vs k = 4, clustering without GFAP, other distance metrics, and survey weighting.

## Screenshots

**Biomarkers and ATN profiles.** The four plasma markers on the log scale (A) and how the 4,465 participants fall into ATN profiles (B). The most common profile is A+/T−/N− (27%), because the Aβ42/40 cutoff sits above the sample median.

![Biomarker distributions and ATN profile prevalence](Figures/PNG_Figures/figure2_combined.png)

**What the k-means clusters look like.** Standardised mean of each biomarker per cluster: cluster 1 is high NfL and pTau181, cluster 2 high GFAP, cluster 3 low on everything, cluster 4 a very high Aβ42/40 ratio.

![Biomarker profiles of the four k-means clusters](Figures/PNG_Figures/figure4_cluster_centroids_heatmap.png)

**ATN against the clusters.** Counts (A) and ATN make-up of each cluster (B). Agreement is low (adjusted Rand index 0.119). The big cluster 3 holds most people from almost every ATN profile, while T+/N+ profiles lean toward cluster 2.

![ATN profile by k-means cluster](Figures/PNG_Figures/figure6_combined.png)

**Choosing k.** The elbow points to 4, the silhouette peaks at 3, and NbClust's most common vote is 2.

![Elbow, silhouette and NbClust results](Figures/PNG_Figures/figure3_combined.png)

## What broke + the fix

A review of the code against its own outputs (December 2026) found these problems. The code is fixed; see the note on outputs below.

- **The cluster table showed 0% N+ in every cluster.** A count column named `N` hid the ATN `N` column inside `summarise()`, so `mean(N == "N+")` compared a number to text. Renamed the count column.
- **Sex and race entered the models as raw numbers.** The code built proper sex and race/ethnicity factors but the ROC, test-set and decline models still used the numeric `GENDER` and `RACE` codes (race 1, 2, 7 as a continuous variable, Hispanic ethnicity ignored). All models now use the factors, with White as the reference group.
- **The ROC results could not show what a biomarker adds.** Age, sex, race and education predict dementia well on their own. The ROC tables now report a covariates-only AUC on the same people and each biomarker's gain over it, with a paired DeLong test, for the full sample and the 30% test set.
- **The R² comparison mixed samples.** The ATN-only model was fit on everyone with follow-up and the cluster models on a smaller subset, so the R² values were not comparable. All three are now fit on the same people, and profiles with a missing biomarker are left out.
- **Seed stability reported meaningless cluster sizes.** k-means numbers its clusters arbitrarily, so "cluster 1" changed from run to run and the size standard deviations (over 1,400) were label switching. Sizes are now sorted before averaging.
- **The cutoff sensitivity table overstated reclassification.** It reported the share of people whose value falls inside the alternative cutoff range as "% reclassified". That is an upper bound, not the number who change class; the column is now named `Pct_Within_Alternative_Range`.
- **Stratified ROC curves would have crashed after the factor fix** because they re-joined columns already in the data (creating `RACE_ETH.x` and `RACE_ETH.y`). Removed the duplicate joins.
- **The VAE was not reproducible** (TensorFlow's seed was not set), the outputs went to lowercase `figures/` and `tables/` folders that don't match this repository, and an unused Bioconductor package (DESeq2) was required. All fixed.

**Two findings that stand regardless of the fixes:**
- Two of the four k-means clusters are tiny: cluster 1 has 51 people and cluster 4 has 14, whose Aβ42/40 ratios (around 0.35 against about 0.065 for everyone else) look like measurement artifacts. Low ATN–cluster agreement partly reflects one giant cluster plus outliers.
- ATN itself is sensitive to its cutoffs: ATN with literature cutoffs and ATN with quartile cutoffs agree only moderately (adjusted Rand index 0.32).

**Note on outputs.** The HRS data are restricted and I no longer have access, so the corrected code has not been rerun. The figures above do not depend on the fixes (clustering uses only the biomarkers, and the ATN cutoffs did not change). These committed outputs come from the old code and should not be cited:

- `Tables/table3_cluster_biomarker_profiles.csv` (N+ percentages)
- `Tables/roc_comparison.csv`, `roc_stratified_equity.csv`, `delong_auc_comparisons.csv`, `fairness_metrics_equity.csv`, `hosmer_lemeshow_results.csv`, and the ROC, calibration and decision-curve figures (old covariate coding)
- `Tables/table9_longitudinal_predictive_utility_*.csv` and `Results/lm_*.txt` (mixed samples, old covariate coding)
- `Tables/tableS10_seed_stability.csv` (cluster sizes) and Panel B of `figureS8_ATN_cutoffs.png` (labelled "% reclassified")
- VAE outputs in `Results/` and the VAE figures (unseeded run)

---

# 🛠️ Repository Structure

| **Folder & File** | **Description** |
|---------------|-------------|
| **Code** | The full R Markdown pipeline, `ATN_vs_ML_Plasma_Biomarkers.Rmd` |
| **Figures** | Exported plots in `PNG_Figures/` and `TIFF_Figures/` (main and supplementary) |
| **Results** | Saved models, latent spaces and serialized analysis objects |
| **Tables** | CSV outputs for all tables |
| **Data** | *(Empty)* Put the HRS files here; raw HRS data are not included |
| **LICENSE** | MIT License |

---

# 🚀 Getting Started

### **1. Clone the Repository**
```bash
git clone https://github.com/efchea1/ATN-vs-Machine-Learned-Plasma-Biomarker-Phenotypes.git
cd ATN-vs-Machine-Learned-Plasma-Biomarker-Phenotypes
```

### **2. Install R and RStudio**
- R ≥ 4.3.0
- RStudio (recommended)

### **3. Install Required R Packages**
```r
install.packages(c(
  "aricode", "cluster", "corrplot", "cowplot", "DiagrammeR", "DiagrammeRsvg",
  "dplyr", "factoextra", "fpc", "ggdendro", "ggplot2", "ggplotify", "ggpubr",
  "GGally", "glue", "gridExtra", "haven", "htmlwidgets", "keras", "lme4",
  "lmerTest", "logistf", "magick", "mclust", "naniar", "NbClust", "networkD3",
  "nnet", "patchwork", "pheatmap", "ppclust", "PredictABEL", "pROC", "readr",
  "reshape2", "ResourceSelection", "reticulate", "rmda", "rsvg", "Rtsne",
  "survey", "tensorflow", "tibble", "tidyr", "tidyverse", "tiff", "umap",
  "viridis", "webshot2"
))
```
The VAE also needs a Python TensorFlow install (`keras::install_keras()` once).

---

# 📁 Data Requirements
HRS data **cannot be redistributed**.

To reproduce the analysis:
1. Register at https://hrs.isr.umich.edu
2. Request access to the **2016 Venous Blood Study** biomarker files
3. Put these three files in `Data/`: `trk2020tr_r.sas7bdat`, `neurobiomarker_sithara.sas7bdat`, `cogimp9220a_r.sas7bdat`
4. Knit from the repository root:
   ```r
   rmarkdown::render("Code/ATN_vs_ML_Plasma_Biomarkers.Rmd")
   ```
   The report writes to `Tables/`, `Figures/PNG_Figures/`, `Figures/TIFF_Figures/` and `Results/`.

# 📜 Citation
If you use this code, please cite:

Chea, E.F.  
ATN Classification and Machine-Learned Plasma Biomarker Phenotypes Reveal Distinct Alzheimer's Pathology in a Population-Based Cohort.  

**Preprint:** DOI: https://doi.org/10.64898/2026.01.02.26343331

**Peer-review journal publication:** *In-progress*

# 👤 Author
**Emmanuel Fle Chea, MPH**  
Independent Researcher • Data Scientist • Biomedical Researcher  
📧 **Email:** emmanuelf.chea@gmail.com

# 📄 License
This project's code is released under the **MIT License**. See the [LICENSE](LICENSE) file for full terms. The HRS data are not included and are governed by the HRS data use terms.
