# drosophila-ageratum-toxicology-analysis
Biostatistical and behavioral/biochemical toxicology analysis of Ageratum conyzoides L. ethanolic leaf extract on Drosophila melanogaster (M.Sc. Zoology Dissertation, Central University of Himachal Pradesh).
# Quantitative Toxicology & Biostatistics Analysis: *Ageratum conyzoides* L. Leaf Extract on *Drosophila melanogaster*

A quantitative behavioral, survival, and biochemical toxicology analysis evaluating the dose-dependent effects of Soxhlet-extracted *Ageratum conyzoides* L. (70% ethanolic leaf extract) on wild-type *Drosophila melanogaster* Meigen across **120** adult flies ($n = 15$ per group + replicate) over **168 hours (7 days)**.

* **Academic Context:** M.Sc. Zoology (Molecular Biology & Molecular Genetics) Dissertation, Central University of Himachal Pradesh (June 2025)
* **Tools & Methods:** Python (`Pandas`, `NumPy`, `SciPy`, `Matplotlib`, `Seaborn`), `IBM SPSS Statistics` (Kaplan–Meier Survival, Log-Rank Mantel–Cox test, One-Way ANOVA with Tukey's HSD post hoc test)

---

## Experimental & Biochemical Methodology

1. **Phytochemical Screening:** Qualitative profiling of *A. conyzoides* leaves collected from Dadroli, Himachal Pradesh (`32.224394° N, 76.15650° E`) confirmed the presence of **alkaloids** (Wagner's test), **flavonoids** (Alkaline Reagent test), **saponins** (Foam test), and **terpenoids** (Salkowski's test).
2. **Survival & Longevity Assay (168 Hours):** Monitored dietary exposure across Control (`0 ppm`), `20 ppm`, `60 ppm`, and `100 ppm` at $25^\circ\text{C}$ and 60–70% humidity.
3. **Locomotor & Neuromuscular Assays:**
   - **Rapid Iterative Negative Geotaxis (RING):** Time (seconds) required to climb a 15 cm vertical distance.
   - **Climbing Assay (%):** Proportion of flies reaching 15 cm within 15 seconds.
4. **Biochemical & Oxidative Stress Assays:**
   - **Bradford Total Protein Assay:** UV-Vis spectrophotometric quantification at `595 nm` against a BSA standard curve ($Y = 0.218X + 0.183, R^2 = 0.934$).
   - **Catalase (CAT) Enzyme Activity Assay:** Kinetic $\text{H}_2\text{O}_2$ decomposition at `240 nm` ($\text{mol/min} \times \text{mg protein}$).

---

## Summary of Experimental Findings (Mean ± SD)

| Treatment Group | 7-Day Mortality (%) | RING Climbing Time (sec) | Climbing Rate (%) | Total Protein (mg/mL) | CAT Specific Activity ($\text{mol/min} \times \text{mg protein}$) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Control (`0 ppm`)** | `0%` | `6.70 ± 0.23` | `100.00%` | `3.61 ± 0.28` | `0.00793 ± 0.00915` |
| ***A. conyzoides* (`20 ppm`)** | `0%` | `13.97 ± 0.35` | `100.00%` | `6.19 ± 0.38` | `0.00075 ± 0.00086` |
| ***A. conyzoides* (`60 ppm`)** | `0%` | `20.12 ± 0.41` | `92.86%` | `8.26 ± 0.39` | `0.00064 ± 0.00073` |
| ***A. conyzoides* (`100 ppm`)** | **`60%`** | **`35.59 ± 0.33`** | **`41.43%`** | `6.85 ± 0.34` | `0.00123 ± 0.00123` |

---

## Key Conclusions

- **Hormetic Window (`20–60 ppm`):** Low-to-moderate concentrations produced **0% mortality**, preserved climbing capacity (`92.86–100%`), and significantly increased total protein levels (`6.19–8.26 mg/mL`, $p < 0.05$), reflecting an adaptive stress and metabolic response.
- **Acute Toxicity Threshold (`100 ppm`):** Exposure to `100 ppm` caused **60% mortality** (Log-Rank $\chi^2 = 35.321, \text{df} = 3, p < 0.05$), a **5.3× increase in climbing latency**, a drop in climbing rate to **41.43%** ($p < 0.05$), reduced protein reserves, and compensatory CAT upregulation.

---

## Repository Contents

```text
├── drosophila_ageratum_toxicology_analysis.ipynb   # Executable biostatistics & visualization notebook
├── drosophila_survival_timecourse.csv              # 168-hour survival counts across 13 timepoints
├── drosophila_behavioral_biochemical_summary.csv   # Group-level behavioral and biochemical assay data
└── README.md
