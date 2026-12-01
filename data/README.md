# About the data files

This folder holds two teaching datasets. `drinks2.csv` is used in the readings for Sections 3 to 5. `cannabis.csv` is used in the practice pages for the same sections. The practice data for Section 2 are simulated inside the practice pages and have no file.

# `drinks2.csv`

`drinks2.csv` is a teaching dataset adapted from the weekend drinking case study in Section 4.10 of Roback, P., & Legler, J. (2021), *Beyond Multiple Linear Regression: Applied Generalized Linear Models and Multilevel Models in R*, CRC Press. The book's chapter is available at https://bookdown.org/roback/bookdown-BeyondMLR/ch-poissonreg.html.

## What the original data are

The book describes an informal survey of 77 students in an introductory statistics course at a dry campus. Students reported how many alcoholic drinks they had the previous weekend. The original variables include the drink count, off-campus residence, sex, and first-year status.

## What we changed for this module

The file is **not** the original data. Three changes were made for teaching.

1. **A treatment variable was added.** The original survey had no intervention. The `group` variable (`control` or `treat`) was created so the dataset can illustrate a treatment comparison. Any "treatment effect" in these data is a teaching device, not a research finding.
2. **The original `sex` variable is not included.**
3. **Ten cases were added** (rows 78 to 87) so that the overall treatment effect is clear enough for first practice in interpreting marginal effects. All ten are upper-class students living on campus.

| Rows | Dorm | Group | Drinks |
|---|---|---|---|
| 78–82 | ytterboe | control | 4, 5, 6, 7, 8 |
| 83–87 | melby | treat | 0, 1, 1, 2, 3 |

The 77 original rows are rows 1 to 77 of this file, unchanged.

## Variables

| Variable | Description |
|---|---|
| `dorm` | Residence hall, or "off campus" |
| `drinks` | Number of alcoholic drinks reported for the previous weekend |
| `group` | Teaching treatment variable, `control` or `treat` |
| `off_campus` | `TRUE` if the student lives off campus |
| `first_year` | `TRUE` if the student is a first-year student |

## A note on model choice

Roback and Legler fit a zero-inflated Poisson model to the original data. With the added treatment variable and cases, a zero-inflated negative binomial model fits these teaching data best, which is the conclusion the module reaches in Section 5.

# `cannabis.csv`

`cannabis.csv` is **simulated**. It does not come from any study, and no real participants are represented. It was generated for this module so that learners can practice the Section 3 to 5 workflow on data that differ from the reading's example.

The simulated scenario is a randomized trial of a brief intervention among 200 young adults who all used cannabis in the past year. Because everyone in the sample is a past-year user, a zero means a month without use, not a non-user. The data were generated from a negative binomial model with no structural zeros, so a negative binomial model is the best fit, and zero-inflated and hurdle models add parameters without improving fit.

| Variable | Description |
|---|---|
| `uses` | Number of occasions of cannabis use in the past 30 days |
| `group` | `control` or `treat` |
| `peer_use` | `TRUE` if the participant reports that close friends use cannabis |
| `tobacco` | `TRUE` if the participant currently uses tobacco |
