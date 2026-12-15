# Data documentation

## Dataset
The project reconstructs a country-year panel from Numbeo's historical Quality of Life rankings for 2016–2025.

**Collection notebook:** [02_reconstruct_numbeo_dataset.ipynb](../notebooks/02_reconstruct_numbeo_dataset.ipynb)

**Source:** https://www.numbeo.com/quality-of-life/rankings_by_country.jsp

The notebook requests one historical country-ranking table per year using Numbeo's `title=YEAR` parameter and combines the available country records.

## Variables
- Rank
- Country
- Quality of Life Index
- Purchasing Power Index
- Safety Index
- Health Care Index
- Cost of Living Index
- Property Price to Income Ratio
- Traffic Commute Time Index
- Pollution Index
- Climate Index
- Year

The cleaned export also retains `Source_URL` so each observation can be traced to its annual ranking page.

## Reproducibility and limitations
- The original `QoL.xlsx` workbook was not included in the referenced public repository. This is a new reconstruction from Numbeo's public historical pages, not a byte-for-byte recovery of that workbook.
- The number of rows may differ from the 752 rows reported for the original workbook because annual country coverage can vary.
- No missing observations are invented or interpolated. The notebook removes incomplete records and negative index values, then removes duplicate country-year pairs.
- Numbeo states that its Quality of Life Index combines purchasing power, pollution, housing affordability, cost of living, safety, healthcare, commute time, and climate. Its formula has changed over time, including before December 2017. Cross-year comparisons should therefore be interpreted cautiously.
- Keep the raw direction of all component indices. Any transformations should be explained and applied explicitly in the modelling notebook.

## Output files
Running the notebook in Google Colab creates:
- `numbeo_qol_2016_2025_reconstructed.csv`
- `numbeo_download_log_2016_2025.csv`

Check Numbeo's terms before redistributing downloaded data.
