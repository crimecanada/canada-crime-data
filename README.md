# Canada Crime Data

Open, ready-to-use tables of police-reported crime in Canada, compiled by [Crime Canada](https://crimecanada.ca) from Statistics Canada data. Every file is a plain CSV with a README that explains each column.

- Interactive statistics by city, province and offence: **https://statistics.crimecanada.ca**
- Police news, missing persons and wanted alerts, and plain-language guides to Canadian criminal law: **https://crimecanada.ca**

## Datasets

| Dataset | Coverage | Rows | DOI |
|---|---|---|---|
| [Crime Severity Index by police service, 2025](data/crime-severity-index-police-services-2025/) | 457 police services (cities, towns, RCMP and OPP detachments) | 457 | [10.5281/zenodo.23989366](https://doi.org/10.5281/zenodo.23989366) |
| [Crime Severity Index by province and metro area, 1998-2025](data/crime-severity-index-provinces-metro-areas-1998-2025/) | Canada, 13 provinces and territories, 40 census metropolitan areas | 1,323 + 2025 ranking | [10.5281/zenodo.23990054](https://doi.org/10.5281/zenodo.23990054) |
| [Homicides by province and metro area, 1961-2025](data/homicides-1961-2025/) | Canada, provinces and territories (1961-2025), metro areas (1981-2025) | see folder | [10.5281/zenodo.23990213](https://doi.org/10.5281/zenodo.23990213) |
| [Crime by offence and metro area, 2005-2025](data/crime-by-offence-metro-areas-2005-2025/) | Canada, 13 provinces and territories, 40 metro areas; impaired driving, shoplifting, car theft, extortion, fraud, flight from police, firearms | 11,392 + 2025 ranking | |

Each folder has the CSV, a README with column definitions and notes, and a short Jupyter notebook with example charts.

## Quick start

```python
import pandas as pd

base = "https://raw.githubusercontent.com/crimecanada/canada-crime-data/main/data"
cities = pd.read_csv(f"{base}/crime-severity-index-police-services-2025/canada-crime-severity-index-by-police-service-2025.csv")

# 10 places with the highest Crime Severity Index, among places with 50,000+ people
print(cities[cities.population >= 50000].nlargest(10, "crime_severity_index")[["police_service", "province", "crime_severity_index"]])
```

## What is the Crime Severity Index?

The Crime Severity Index (CSI) measures both the amount and the seriousness of police-reported crime. Each offence is weighted by the average sentence courts give for it, so a homicide counts far more than a minor theft. The index is set to 100 for Canada in 2006; in 2025 it was 75.0. Read more: https://statistics.crimecanada.ca/crime-severity-index

## Also available on

- Kaggle: [crimecanada](https://www.kaggle.com/crimecanada)
- Hugging Face: [Crimecanada](https://huggingface.co/Crimecanada)
- Zenodo: DOIs listed above

## Source

Statistics Canada, Uniform Crime Reporting Survey and Homicide Survey (tables 35-10-0026, 35-10-0061, 35-10-0063, 35-10-0064, 35-10-0068, 35-10-0071, 35-10-0186 to 35-10-0190). Reshaped and combined by Crime Canada. Updated each year after Statistics Canada releases new police-reported crime data (usually in July).

## Licence

- Underlying data: [Statistics Canada Open Licence](https://www.statcan.gc.ca/en/terms-conditions/open-licence).
- This compilation: [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may reuse, share and adapt it, including commercially, with credit and a link.

## How to cite

> Crime Canada (2026). *Canada Crime Data: police-reported crime statistics by city, province and metro area* [Data set]. Statistics Canada data. https://github.com/crimecanada/canada-crime-data

Or cite a single dataset with its DOI (see the table above). A `CITATION.cff` file is included, so GitHub shows a "Cite this repository" button.

## Contact

Questions or corrections: info@crimecanada.ca · https://crimecanada.ca
