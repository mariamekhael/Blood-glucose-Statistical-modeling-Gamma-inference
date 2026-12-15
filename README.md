# Statistical Modeling & Inference of Blood Glucose Measurements

Course project for **Probability & Statistics II** (Topic : Healthcare Analytics) at the **Faculty of Computer and Data Science, Alexandria University**.

## Research Question
Which continuous probability distribution best models 2-hour oral glucose tolerance test (OGTT) plasma glucose concentrations ($X$, in $\text{mg/dL}$) among adult women aged $21+$ in the NIDDK Pima Indians cohort, and what is the true population mean within a **95% confidence interval**?

## Data Preparation & Independence
- **Raw records:** 768 patient rows across 9 clinical attributes (NIDDK Pima Indians Diabetes dataset via Kaggle).
- **Cleaning:** Removed 5 physiologically impossible `0 mg/dL` glucose entries, leaving **$n = 763$** valid observations.
- **Independence:** Each observation represents a unique patient without repeated measures from the same individual.

## Key Results Summary
- **Descriptive statistics ($n = 763$):** Mean = `121.69 mg/dL`, Median = `117.00 mg/dL`, SD = `30.54 mg/dL`, IQR = `42.0 mg/dL` (`Q1 = 99.0`, `Q3 = 141.0`), Skewness = `+0.531`, with `0` IQR outliers within `[36.0, 204.0] mg/dL`.
- **Distribution selection & estimation:** $\text{Gamma}(\alpha, \beta)$ is selected over $\mathcal{N}(\mu, \sigma^2)$ due to strictly positive support $(0, \infty)$ and right-skewness modeling:
  - **Gamma (MOM):** $\hat{\alpha} = 15.8808$, $\hat{\beta} = 7.6625\text{ mg/dL}$
  - **Gamma (MLE):** $\hat{\alpha} = 16.2264$, $\hat{\beta} = 7.4993\text{ mg/dL}$
- **95% Confidence Interval for $\mu$:** `(119.52, 123.86) mg/dL` ($\text{SE} = 1.1055\text{ mg/dL}$, $\text{df} = 762$, $t_{0.025, 762} = 1.9631$, $\text{ME} = 2.1701\text{ mg/dL}$).

## Visualizations
![Descriptive Histogram and Boxplot](figures/figure1_descriptive.png)

![Goodness-of-Fit Comparison](figures/figure2_goodness_of_fit.png)

## Project Files & Documentation
- **Code & Outputs:** [Jupyter Notebook](notebook/blood_glucose_analysis.ipynb)
- **Written Report:** [Project Report (PDF)](docs/Blood_Glucose_Project_Report.pdf)

## Tools & Acknowledgements
- Built with Python (`pandas`, `NumPy`, `SciPy`, `Matplotlib`).
- Dataset citation: Smith et al. (1988), NIDDK Pima Indians Diabetes dataset.
