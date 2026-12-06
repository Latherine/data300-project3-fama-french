# Project 3: Fama–French Factors (DATA 300, Fall 2026)

How much do the size (SMB) and value (HML) factors improve the explanation of monthly
stock portfolio returns beyond the market factor alone, and can a random forest improve
on the three-factor regression?

## Structure

```
data/raw/
  F-F_Research_Data_Factors.csv   # Mkt-RF, SMB, HML, RF (monthly + annual)
  25_Portfolios_5x5.csv           # 25 Size x Book-to-Market portfolios
  *.zip                           # original downloads
project3.ipynb                    # main notebook
```

## Data sources (downloaded 2026-12-06)

- [Fama/French 3 Factors CSV](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/ftp/F-F_Research_Data_Factors_CSV.zip)
- [25 Portfolios Formed on Size and Book-to-Market CSV](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/ftp/25_Portfolios_5x5_CSV.zip)
- [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)
- Fama, E. F., and French, K. R. (1993). Common risk factors in the returns on stocks and bonds. *Journal of Financial Economics*, 33(1), 3–56. https://doi.org/10.1016/0304-405X(93)90023-5

## Setup

```
pip install -r requirements.txt
jupyter notebook project3.ipynb
```
