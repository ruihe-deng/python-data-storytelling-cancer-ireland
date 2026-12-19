# Cancer Trends Among Young People in Ireland, 1994–2022

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ruihe-deng/python-data-storytelling-cancer-ireland/blob/main/cancer_trends_young_people_ireland.ipynb)

This is my data storytelling project in Python. I used 29 years of National Cancer Registry Ireland (NCRI) data to look at how cancer diagnoses among people under 50 in Ireland changed between 1994 and 2022, and which age groups, sexes and cancer types are behind the change.

I'm an international student who recently moved to Ireland, so I wanted to understand the health of people here, especially people close to my own age. Most public reporting on cancer in Ireland focuses on older people or on overall rates, so I chose to focus on younger people instead.

## Full report (HTML)

If you just want to read the analysis without running any code, open [cancer_trends_young_people_ireland.html](cancer_trends_young_people_ireland.html). It's the full notebook with all outputs and figures, exported after running every cell. GitHub shows the HTML code instead of the page, so download the file (click it, then the download button) and open it in your browser.

## Question and audience

- **Question:** How has the number of cancer diagnoses among young people in Ireland changed between 1994 and 2022, and which age groups, sexes and cancer types are driving that change?
- **Stakeholder:** The National Cancer Control Programme (NCCP), Ireland
- **Decision:** Should service planning treat adults aged 25 to 49 as a separate group with its own needs?

## Key findings

- Invasive cancer cases at ages 25–49 more than doubled, from 1,402 in 1994 to 2,967 in 2022 (+112%). Most of the rise happened before 2009.
- Under-25 cases stayed low and fairly flat, about 230 to 350 a year.
- The 50+ group also more than doubled, so the 25–49 share of all cases barely moved (11.4% in 1994, 11.6% in 2022).
- Most of the growth comes from women, especially women in their forties.
- Breast cancer is the biggest single driver: it went from 391 to 851 cases a year for women aged 25–49. Melanoma, thyroid and testicular cancer also rose.

## Data

- **Source:** National Cancer Registry Ireland (NCRI), [Cancer Incidence Statistics](https://www.ncri.ie/en/statistics/incidence-statistics): case numbers by age, sex and cancer type, 1994–2022
- **Accessed:** 11 November 2026
- **Size:** 138,330 rows, 6 columns (cancer, age group, region, sex, year, case numbers)
- **Permissions:** Publicly available, aggregated statistics with no personal data. I use it for non-commercial academic work and cite NCRI as the source.

The data file is included in this repo, in the same folder as the notebook:

```
NCRI_Ireland_Cancer_Cases_by_Age_Sex_and_Type_1994-2022.xlsx
```

## What's in the notebook

1. **Data cleaning and EDA:** checks for missing values, duplicates, categories and year range; converts case numbers to integers; groups the 18 age bands into three segments (Under 25, 25–49, 50+); checks that Males + Females equals Both.
2. **Derived measures:** change from 1994 to 2022, a growth index (1994 = 100), year-over-year change and each segment's share of all cases.
3. **Five figures**, each a different chart type:
   - Figure 1 – Line chart: invasive cancer cases per year, under 25 and 25–49
   - Figure 2 – Box plot: year-over-year change by age segment
   - Figure 3 – Clustered bar chart: each younger group's share of all cases
   - Figure 4 – Scatter plots with trend lines: cases by sex and five-year age band, 25–49
   - Figure 5 – Heatmap: top five cancers by sex at ages 25–49
4. **Stakeholder-focused analysis:** key finding, evidence, interpretation, recommendations for the NCCP, limitations and ethics.

All colours use the colour-blind-safe Okabe-Ito palette, with markers and hatching as extra cues.

## How to run

**Option 1 – Google Colab:** click the "Open in Colab" badge above. Colab only opens the notebook, not the rest of the repo, so upload the Excel file from this repo to the Colab session first, then run all cells.

**Option 2 – Locally:**

```bash
git clone https://github.com/ruihe-deng/python-data-storytelling-cancer-ireland.git
cd python-data-storytelling-cancer-ireland
pip install pandas numpy seaborn matplotlib openpyxl jupyter
jupyter notebook cancer_trends_young_people_ireland.ipynb
```

The Excel file comes with the clone, so the notebook can find it straight away. `openpyxl` is needed for pandas to read `.xlsx` files.

## Limitations

- NCRI hides any count below five (shown as `<5`), which affects about 72% of rows. I kept these as missing, not zero, so totals for rare cancers and small groups are too low.
- The charts show case counts, not rates. Ireland's population grew a lot over this period, so more cases doesn't mean each young adult has a higher risk.
- The findings are patterns over time, not causes. The data has nothing on stage, survival, deaths or region.

## References

- Government of Ireland. (n.d.). *Screening and CervicalCheck*. gov.ie. https://www.gov.ie/en/policy-information/c00eaf-screening-and-cervicalcheck/
- Health Service Executive. (n.d.). *About CervicalCheck*. HSE. https://www.hse.ie/conditions/cervical-screening/about-the-programme/about-cervicalcheck/
- National Cancer Registry Ireland. (2026). *Cancer in Ireland 1994–2023: Annual statistical report of the National Cancer Registry*. NCRI. https://www.ncri.ie
- National Cancer Registry Ireland. (n.d.). *Cancer incidence statistics* [Data set]. Retrieved November 11, 2026, from https://www.ncri.ie/en/statistics/incidence-statistics

## License

This project is under the [MIT License](LICENSE).
