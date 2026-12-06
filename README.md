# Estimating the Burden of Ischemic Heart Disease in India (1990–2023)

**Authors:** Anil Sharma, Md Shadaab Hussain, Kashish Kukreja  
**Course:** Health Economics (MPE 154)

## Overview
This project estimates India's 2023 Ischemic Heart Disease (IHD) burden bottom-up from mortality and prevalence data using Disability-Adjusted Life Years ($\text{DALYs} = \text{YLL} + \text{YLD}$), validates the estimates against published IHME Global Burden of Disease (GBD) 2023 figures, and benchmarks India's age-standardised IHD trajectory against High-SDI countries from 1990 to 2023.

## Repository Contents
* **`IHD_DALY_Report_India_1990_2023.pdf`** — Full empirical report covering methodology, bottom-up YLL/YLD reconstruction, age-sex distribution, log-linear AAPC trend regressions, policy implications, and limitations.
* **`DALY_Estimation_and_Trend_Analysis.xlsx`** — Complete Microsoft Excel workbook containing single-year GBD reference life tables, composite disability weight calculations, age-sex DALY tables, and AAPC trend regressions.
* **`IHD_DALY_Presentation.pptx`** — Slide deck summarizing key findings, visual comparisons, and policy recommendations.

## Key Findings
* **Bottom-Up Validation:** Reconstructed India's 2023 IHD burden at **38.1 million DALYs** (within **+2.6%** of GBD's published 37.2 million estimate), driven overwhelmingly by premature mortality (**95.1% YLL** vs. **4.9% YLD**).
* **Premature & Male-Skewed Burden:** **71.2%** of DALYs and **52.3%** of IHD deaths occur before age 70, peaking between ages 55 and 69 (**40.6%** of total DALYs). Men account for **63.7%** of total DALYs, with the male-to-female ratio peaking at **2.91** in the 40–44 age group.
* **Widening Gap vs. High-SDI Countries:** Between 1990 and 2023, the ratio of India's age-standardised IHD DALY rate to High-SDI countries widened from **1.03** (3,524 vs. 3,423 per 100,000) to **1.75** (2,903 vs. 1,663 per 100,000), driven by rapid declines in High-SDI regions ($\text{AAPC} = -2.51\%$) compared to India's nearly flat 34-year trend ($\text{AAPC} = -0.20\%$).
* **Post-2012 Inflection:** India's age-standardised rate peaked in 2012 (3,710.6 per 100,000) and has since declined at roughly **2.51% per year** (2012–2023), halting further divergence without yet closing the gap.

## Data & Methods
* **Data Source:** IHME Global Burden of Disease Study 2023 (GBD Results Tool & Theoretical Minimum Risk Life Table).
* **Tools Used:** Microsoft Excel (`SLOPE`, `EXP`, and life-table lookups).
