# The Impact of Protein on Food Insecurity Levels Between Continents

## Overview
This project investigates whether protein supply helps explain or predict food insecurity levels across countries and continents. Using data from the United Nations, we analyze the relationship between protein supply (grams per capita per day) and food insecurity prevalence across Africa, the Americas, Europe, and Asia & Oceania.

## Research Question
**Does protein supply help explain or predict food insecurity levels across countries?**

## Data Sources
- **Food_Insecurity.csv** — Prevalence of food insecurity by country and year
- **Protein.csv** — Protein supply (grams per capita per day) by country and year
- **gdp.csv** — GDP by country and year

All data is sourced from the United Nations Food and Agriculture Organization (FAO).

## Variables
- **Response variable (Y):** Food insecurity prevalence
- **Predictor variable:** Protein supply (g/capita/day)
- **Additional predictors:** GDP, year, continent

## Countries Included
| Continent | Examples |
|---|---|
| Africa | Nigeria, Ethiopia, Kenya, South Africa, Egypt, and 40+ more |
| Americas | USA, Brazil, Canada, Mexico, Haiti, Guatemala, and more |
| Europe | France, Germany, UK, Italy, Ukraine, and more |
| Asia & Oceania | India, Japan, Australia, Bangladesh, Philippines, and more |

## Models
Four regression models were compared:

| Model | Description |
|---|---|
| **Model A (Full)** | Food insecurity ~ protein + GDP + year + continent |
| **Model B (Restricted)** | Food insecurity ~ protein only |
| **Model C (Additive)** | Food insecurity ~ protein + continent |
| **Model D (Interaction)** | Food insecurity ~ protein × continent + log(GDP) |

Model D (interaction model) was selected as the best-performing model.

## Files
- `18_april_2026_draft_soundarya.Rmd` — Main R Markdown analysis file
- `Food_Insecurity.csv` — Food insecurity dataset
- `Protein.csv` — Protein supply dataset
- `gdp.csv` — GDP dataset
- `README.md` — Project overview (this file)

## How to Run
1. Clone this repository
2. Open `18_april_2026_draft_soundarya.Rmd` in RStudio
3. Make sure the following R packages are installed:
   - `ggplot2`, `dplyr`, `stargazer`, `corrplot`, `MASS`, `tidyr`, `car`, `flextable`
4. Place all CSV files in the same folder as the `.Rmd` file
5. Click **Knit** to generate the report

## Authors
Soundarya Lakshmi Rajendran , Olivia Carzon, Alialrida Chokr 
