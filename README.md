# BIOSTAT-702-Final-Project  
## Project's purpose  
The goal of this project is to use descriptive statistics, chi-square tests, logistic regression, Cochran-Mantel-Haesel (CMH) tests, and Breslow-Day tests to examine the association between political party affiliation (Democrat vs. Republican) and belief on differences in emotional expression between men and women (societal expectations vs. biological factors) while controlling for age. 

## Data  
Data is taken from Pew Research Center, Wave 154: https://www.pewresearch.org/dataset/american-trends-panel-wave-154/.  
Interest taken from the following article: https://www.pewresearch.org/social-trends/2024/10/17/how-americans-see-men-and-masculinity/.  

## File Structure  
This repository contains the following files:  
- `.gitignore`
- `ATP W154 Codebook.xlsx`: Data Dictionary
- `ATP W154 Methodology.pdf`:
- `ATP W154 Questionnaire.pdf`: Wave 154 American Trends Survey
- `ATP W154 Readme`: Readme for raw data
- `ATP W154.csv`: raw data .csv file
- `ATP W154.sav`: raw data .sav file
- `BIOSTAT-702-Final-Project.Rproj`: R Project file
- `Final Project R Markdown.Rmd`: R Markdown file
- `Final-Project-R-Markdown.docx`: Knitted .docx file

## Variables
| **Column Name** | **Definition** | **Values** | **Labels** | 
| :--- | :--- | :--- | :--- |
| F_AGECAT | Age category | 1 | 18-29 |
|          |              | 2 | 30-49 | 
|          |              | 3 | 50-64 |
|          |              | 4 | 65+ |
|          |              | 99 | Refused | 
| F_PARTYLN_FINAL | Party lean | 1, 2, 99 | The Republican Party, The Democratic Party, Refused |
| DIFF2_d_W154 | Thinking specifically about the differences between men and women when it comes to how they express their feelings, what do you think these differences are based on? | 1, 2, 99 | Mostly based on biological differences between men and women, Mostly based on different expectations society has for men and women, Don't know/Refused/Web blank | 


## Reproducibility  
For this project, I used `r R.version.string`, version `r packageVersion("dplyr")` of the dplyr package, version `r packageVersion("tidyverse")` of the tidyverse package, version `r packageVersion("gtsummary")` of the gtsummary package, version `r packageVersion("ggplot2")` of the ggplot2 package, version `r packageVersion("patchwork")` of the patchwork package, and version `r packageVersion("DescTools")` of the DescTools package.  

## Author & Date
Saya Zeleznik. December 14th, 2026. 
