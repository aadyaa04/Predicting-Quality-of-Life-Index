# Data documentation

## Sources
- Quality of Life target: Numbeo country-level Quality of Life Index historical observations. Use official historical country rankings/pages and record exact URLs and retrieval dates for every extract.
- Predictors: World Bank World Development Indicators API: https://api.worldbank.org/v2

## World Bank indicators
| Code | Variable |
|---|---|
| NY.GDP.PCAP.KD | GDP per capita, constant US$ |
| NY.GDP.MKTP.KD.ZG | GDP growth (%) |
| FP.CPI.TOTL.ZG | Inflation (%) |
| SL.UEM.TOTL.ZS | Unemployment (%) |
| SP.DYN.LE00.IN | Life expectancy |
| SE.SEC.ENRR | Secondary school enrolment (%) |
| EN.ATM.PM25.MC.M3 | PM2.5 exposure |
| SP.URB.TOTL.IN.ZS | Urban population (%) |
| NE.TRD.GNFS.ZS | Trade (% of GDP) |
| EG.ELC.ACCS.ZS | Access to electricity (%) |

## Target file format
numbeo_qol_2016_2025.csv must contain country, year, and quality_of_life_index. Do not invent missing observations or interpolate the target. Preserve source URLs and retrieval dates in a separate collection log. Numbeo indices are crowd-sourced estimates and their methodology has changed over time; document this limitation in the analysis.

## Licensing and data handling
Check the terms for each source before redistributing downloaded data. World Bank API documentation: https://datahelpdesk.worldbank.org/knowledgebase/topics/125589-developer-information.
