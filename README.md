# Age and Maximum Heart Rate During Exercise Testing

**DATASCI 203 Final Project**  
**Authors:** Aditi Chaudhari, Sruthi Chintalacharuvu, Evan Rohlfs, Jalyin Gonzalez


---
## Overview

This repository contains the clinical dataset, RStudio project environment, and end-to-end R Markdown workflow analyzing how chronological age relates to peak achieved heart rate (`MaxHR`) during exercise stress testing across **918 coronary angiography patients**.
> **Research Question:** *What is the relationship between an individual’s age and their maximum heart rate during exercise testing, among clinical patients?*


## Repository Structure

    ├── data/
    │   └── LISCENSE 
    │   └── heart.csv                 # Deduplicated clinical heart disease dataset (n = 918)
    ├── .gitignore                    # Git ignore rules for R / RStudio build artifacts
    ├── final_report.Rmd              # Complete reproducible R Markdown analysis & PDF report
    └── mids-203-final-project.Rproj  # RStudio project configuration file

---

### Prerequisites
- **R** (`>= 4.2.0`) with a LaTeX distribution (e.g., TinyTeX) for PDF compilation
- Required R packages (loaded in `final_report.Rmd`):

      install.packages(c("tidyverse", "sandwich", "lmtest", "stargazer", "rmarkdown"))

---
## Data & Literature Sources

1. **AHA Exercise Standards:** Fletcher et al. (2013). *Exercise Standards for Testing and Training: A Scientific Statement From the American Heart Association.* [https://doi.org/10.1161/CIR.0b013e31829b5b44](https://doi.org/10.1161/CIR.0b013e31829b5b44)
2. **Kaggle Dataset:** Fedesoriano. *Heart Failure Prediction Dataset*. [https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)
3. **Angiography Cohort Study:** Detrano et al. (1989). *International application of a new probability algorithm for the diagnosis of coronary artery disease.* [https://doi.org/10.1016/0002-9149(89)90524-9](https://doi.org/10.1016/0002-9149(89)90524-9)
4. **UCI Repository:** Janosi et al. *Heart Disease Dataset.* [https://doi.org/10.24432/C52P4X](https://doi.org/10.24432/C52P4X)
