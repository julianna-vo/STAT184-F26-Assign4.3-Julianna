# STAT 184 Assignment 4.3: COVID-19 Mortality by Age and Vaccine Status

## Introduction
This repository holds my work for STAT 184 Assignment 4.3, which focuses on
organizing a data project with GitHub. It includes a Quarto analysis from a
previous assignment (Assignment 4.1) that explores how COVID-19 mortality
rates differ across **age groups** and **vaccination status**.

The analysis uses `covid_dataset.csv`, a case-level dataset where each row is
one person with their age group, vaccine status, and outcome.

**Repository structure**
- `code/` – Quarto file with the analysis (`Assignment_4.1.qmd`)
- `data/` – local data folder (see `directory_metadata.txt`; the CSV itself is not uploaded)
  
- ## Implementation
The analysis was done in R using the **tidyverse** (`dplyr` for data wrangling
and `ggplot2` for visualization).

1. **Loaded the data** from the local `data/` folder.
2. **Grouped** people by age group and vaccine status.
3. **Summarized** each group to get the total number of people, the number of
   deaths, and the mortality rate (deaths ÷ total):

```r
mortality_rates_vaccine_status_age <- covid_data |>
  group_by(age_group, vaccine_status) |>
  summarize(
    Total = n(),
    Deaths = sum(outcome == "death"),
    mortality_Rate = Deaths / Total
  )
```

4. **Visualized** the mortality rates with a side-by-side (dodged) bar chart so
   vaccinated and unvaccinated groups can be compared within each age group.

**Issues and solutions**
- *Keeping the data out of GitHub:* The dataset shouldn't be uploaded to the
  remote repo, so I added `data/covid_dataset.csv` to `.gitignore`. It stays
  on my computer, and `directory_metadata.txt` explains what the folder holds.
- *Hidden macOS files:* GitHub Desktop picked up a `.DS_Store` file, so I added
  it to `.gitignore` to keep it out of future commits.

  ## Results
![Mortality rates by age group and vaccine status](PASTE-IMAGE-HERE)

- Mortality rates rise with age.
- The **50+ unvaccinated** group had the highest mortality rate.
- Within each age group, unvaccinated people had higher mortality rates than
  vaccinated people, which suggests vaccination is associated with lower risk
  of death. (This is an association, not proof of causation.)

**What I learned:** how to set up a GitHub repo from a template, keep data
files local with `.gitignore`, document folders with metadata, and use
commit messages to track changes. I'll use this workflow for my final project.

## Contact
Julianna Vo – [yourPSUid@psu.edu](mailto:yourPSUid@psu.edu)
