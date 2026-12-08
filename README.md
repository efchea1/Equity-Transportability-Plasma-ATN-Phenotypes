<div align="center">

<h1><strong>Equity & Transportability of Plasma ATN Phenotypes</strong></h1>
<h3><strong>Reproducible Pipeline for Fairness, Calibration, and Population‑Representative Evaluation of Plasma Alzheimer’s Biomarkers</strong></h3>

<p>
<img src="https://img.shields.io/badge/Made%20with-R-276DC3.svg">
<img src="https://img.shields.io/badge/Data-HRS%202016-blue.svg">
<img src="https://img.shields.io/badge/Focus-Health%20Equity-purple.svg">
<img src="https://img.shields.io/badge/Open%20Science-Reproducible-green.svg">
</p>

</div>

---

Do plasma Alzheimer's biomarkers work equally well for everyone, and do findings from clinic samples hold up in the US population? This repository holds the full analysis behind the preprint *Equity and Transportability of Plasma ATN Phenotypes in a Population-Representative U.S. Aging Cohort*, using **4,427 adults** from the Health and Retirement Study (HRS) 2016 Venous Blood Study.

## The problem

Blood tests for amyloid (A), tau (T) and neurodegeneration (N) are moving toward routine use, but their cutoffs were set in clinic and research samples that are mostly White, highly educated and recruited by convenience. Two questions follow:

- **Fairness:** does an ATN-based flag catch cognitive impairment equally well across race/ethnicity, sex and education?
- **Transportability:** do biomarker-cognition associations change when the sample is weighted to represent the US population aged 50 and over?

## What I built

One R Markdown pipeline (`Code/Equity_Study.Rmd`) that:

1. **Classifies ATN status** and an "AD pathology" flag (A+ and T+) for each participant.
2. **Weights to the US population** with the HRS survey design (`PVBSWGTR`, strata, clusters) and compares weighted with unweighted prevalence and associations.
3. **Measures fairness** of the A+T+ flag for 2016 cognitive impairment (Langa-Weir CIND or dementia): sensitivity, false-positive rate, PPV and NPV by race/ethnicity, sex, race × sex and education, with 95% confidence intervals.
4. **Checks calibration** by race/ethnicity, race-specific cutpoints, biomarker × race and × education interactions, vascular adjustment, and sensitivity to cutpoints and missing data.

## Screenshots

**Conceptual model.** Demographic factors can affect both the biomarkers and cognitive test scores, which is why fairness and transportability have to be checked rather than assumed.

![Conceptual diagram](Figures/PNG_Figures/Figure_Conceptual_Diagram.png)

**Weighted vs. unweighted associations with 2016 cognition.** Tau positivity is linked to lower scores in both; the neurodegeneration association weakens after weighting, and amyloid shows no clear association either way. ATN prevalence barely moves with weighting (A+T+: 12.1% unweighted, 11.6% weighted).

![Weighted and unweighted biomarker-cognition coefficients](Figures/PNG_Figures/Figure_Transportability_Forest.png)

**Fairness metrics by group.** The A+T+ flag catches about twice as many impaired White participants as impaired Black or Hispanic participants, but it also raises more false alarms among White participants.

![TPR, FPR, PPV and NPV by race/ethnicity and sex](Figures/PNG_Figures/Figure_Fairness_Metrics.png)

## What I found

| Group | Impaired | Sensitivity (TPR) | False-positive rate | PPV |
|---|---|---|---|---|
| White | 15% | 23.4% (19.7-27.6) | 12.9% (11.6-14.3) | 24.5% (20.7-28.9) |
| Black | 31% | 11.4% (7.9-16.2) | 7.6% (5.6-10.2) | 40.0% (29.0-52.1) |
| Hispanic | 31% | 11.7% (8.0-16.8) | 4.6% (3.0-6.9) | 53.3% (39.1-67.1) |

95% Wilson intervals, computed from the counts in `Tables/Table_Fairness_Metrics_Race.csv`. The White-Black gap in sensitivity is 12.0 points (95% CI 6.0 to 17.5), and the male-female gap is 8.2 points (3.2 to 13.3).

The gap is real, but "the biomarker is less sensitive for Black and Hispanic adults" is only part of the story. Black and Hispanic participants were twice as likely to be classed as impaired, yet less often A+T+. When they were flagged, the flag was more often right (higher PPV, lower false-positive rate). Much of the impairment in these groups is not explained by amyloid and tau, which points to other causes of low cognitive scores (vascular disease, education and test bias in the Langa-Weir measure) as much as to the blood test. The same pooled model under-predicts impairment for Black and Hispanic participants (mean predicted 19% vs. 31% observed) and over-predicts it for White participants (21% vs. 15%).

## What broke + the fix

A review of the code against its own outputs (December 2026) found these problems. The code is fixed; see the note on outputs below.

- **Fairness gaps had no uncertainty.** TPR differences were reported as single numbers. The tables now carry Wilson 95% intervals for TPR, FPR and PPV, the impairment rate and the A+T+ rate in each group, and the disparity table has Newcombe intervals for each difference.
- **The calibration slope was computed on the wrong scale.** It came from a straight-line regression of the outcome on predicted probability. It is now a logistic recalibration (slope on the log-odds scale) with calibration-in-the-large.
- **The calibration plot drew smooth curves through very few points.** The model has three yes/no predictors, so it makes at most 8 distinct predictions; splitting those into deciles put people with the same prediction in different bins. Points are now grouped by predicted value and joined by lines.
- **The fairness heatmap hid data.** Its colour scale stopped at 35%, so higher sensitivities showed as grey; Hispanic participants were left out; and cells were filtered on group size rather than on the number of impaired people that sensitivity is computed from. All fixed.
- **Missing cognition would have counted as "not impaired"** (`%in%` turns a missing value into FALSE). It now stays missing. No one in the current sample was affected.
- **Paths only worked on one computer.** The report now reads from `Data/` and writes to `Tables/`, `Figures/PNG_Figures/`, `Figures/TIFF_Figures/` and `Results/`.

**Cutoffs differ from the companion repositories, on purpose.** This study uses Aβ42/40 < 0.063, pTau181 > 2.5 pg/mL and N+ = NfL > 20 or GFAP > 100 pg/mL. The two companion projects ([Scalable Plasma Biomarker Phenotyping](https://github.com/efchea1/Scalable-Plasma-Biomarker-Phenotyping-for-Alzheimer-s-Disease) and [ATN vs. Machine-Learned Phenotypes](https://github.com/efchea1/ATN-vs-Machine-Learned-Plasma-Biomarker-Phenotypes)) use 0.067, 2.2 and NfL alone. The preprint's results depend on these values, so they are kept. None of the cutoffs was set on the assays HRS used (Quanterix Simoa in plasma; pTau181 in serum), so all should be treated as provisional. In regression tables, Black is the reference group for race/ethnicity.

**Note on outputs.** The HRS data are restricted and I no longer have access, so the corrected code has not been rerun. The figures and the table above do not depend on the fixes. These committed outputs come from the old code and should not be cited:

- `Tables/Table_S6_Calibration_Statistics.csv` (slope and intercept columns; the mean predicted and observed rates are unaffected) and `Figures/PNG_Figures/Figure_S3_Calibration_by_Race.png`
- `Tables/Table_S8_Fairness_Landscape.csv` and `Figures/PNG_Figures/Figure_Main_Fairness_Heatmap.png`
- The fairness tables are correct but lack the new interval columns

---

# 🛠️ Repository Structure

| **Folder & File** | **Description** |
|-------------------|-----------------|
| **Code** | Full R Markdown pipeline (`Equity_Study.Rmd`) implementing all analyses: survey weighting, fairness metrics, calibration, interactions, sensitivity analyses |
| **Figures** | All exported plots in `PNG_Figures/` and `TIFF_Figures/` |
| **Tables** | CSV outputs for all tables (TPR/FPR by subgroup, calibration statistics, interaction models, stratified regressions, cutpoint analyses, etc.) |
| **Results** | Saved model objects, bootstrap outputs, and intermediate analysis artifacts |
| **Data** | *(Empty)* - HRS data cannot be redistributed; users must obtain data from HRS |
| **License** | MIT License |

---

# 🚀 Getting Started

### **1. Clone the Repository**
```bash
git clone https://github.com/efchea1/Equity-Transportability-Plasma-ATN-Phenotypes.git
cd Equity-Transportability-Plasma-ATN-Phenotypes
```

---

### **2. Install R and RStudio**

- R ≥ 4.3.0

- RStudio recommended

---

### **3. Install Required R Packages**

```r
packages <- c(
  "dplyr","tidyr","ggplot2","survey","pROC","tableone","knitr","kableExtra",
  "gridExtra","scales","broom","boot","caret","haven","DiagrammeR",
  "DiagrammeRsvg","rsvg","cutpointr","readr","plotROC","ROCR"
)

install.packages(setdiff(packages, rownames(installed.packages())))
```

---

# 📁 Data Requirements

To reproduce the analysis:

1. Register at: https://hrs.isr.umich.edu

2. Request access to the 2016 Venous Blood Study biomarker files

3. Put these files in `Data/`: `trk2020tr_r.sas7bdat`, `neurobiomarker_sithara.sas7bdat`, `cogimp9220a_r.sas7bdat`, and the 2016 core health section `H16C_R.da`

4. Knit from the repository root:
   ```r
   rmarkdown::render("Code/Equity_Study.Rmd")
   ```

The pipeline includes all preprocessing, survey design specification, modeling, and figure/table generation.

---

# 📜 Citation

If you use this code, please cite:

**Chea, E.F.**

*Equity and Transportability of Plasma ATN Phenotypes in a Population‑Representative U.S. Aging Cohort.*  

**Preprint:** DOI: 10.64898/2026.01.31.26344775

**Peer-review journal publication:** *In-progress*

---

# 👤 Author
**Emmanuel Fle Chea, MPH**  
Independent Researcher • Health Data Scientist • Equity‑Focused Methodologist

📧 **Email:** emmanuelf.chea@gmail.com

---

# 📄 License
This project's code is released under the **MIT License**. See the [LICENSE](LICENSE) file for full terms. The HRS data are not included and are governed by the HRS data use terms.
