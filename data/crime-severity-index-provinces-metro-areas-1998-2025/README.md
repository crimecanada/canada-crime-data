# Crime Severity Index by Province and Metro Area, Canada 1998-2025

Police-reported Crime Severity Index (CSI) for Canada, the 13 provinces and territories, and Canada's 40 census metropolitan areas (CMAs), every year from 1998 to 2025: overall, violent, non-violent and youth index, weighted clearance rate and the change from the previous year. A second file ranks the 40 metro areas for 2025.

- Most dangerous cities in Canada (2025 ranking with charts): https://statistics.crimecanada.ca/most-dangerous-cities-canada
- Safest cities in Canada: https://statistics.crimecanada.ca/safest-cities-canada
- Crime Severity Index explained, plus a filterable table of 457 police services: https://statistics.crimecanada.ca/crime-severity-index

## Files
| File | Contents |
|---|---|
| canada-crime-severity-index-provinces-metro-areas-1998-2025.csv | One row per place and year (1,323 rows) |
| canada-metro-areas-crime-severity-ranking-2025.csv | The 40 metro areas ranked by 2025 index, highest first |

## Columns
| Column | Meaning |
|---|---|
| geography / metro_area | Canada, province or territory, or metro area (CMA) |
| geography_type | Canada, Province/territory or Metro area (CMA) |
| province | Province of the metro area (Ottawa-Gatineau: Ontario/Quebec) |
| statcan_code | Statistics Canada geographic code |
| year | Reference year |
| csi | Crime Severity Index (base 2006 = 100; Canada 2025 = 75.0) |
| violent_csi | Violent Crime Severity Index |
| non_violent_csi | Non-violent Crime Severity Index |
| youth_csi | Youth Crime Severity Index (blank where not published) |
| weighted_clearance_rate | Share of incidents solved by police, weighted by seriousness, % |
| csi_change_pct | Change in the index from the previous year, % |

## Notes
- The index weights each offence by its average court sentence, so serious crimes count more than minor ones.
- Metro areas are census metropolitan areas, which include suburbs. For individual cities and towns (police services), see the 457-row dataset: https://doi.org/10.5281/zenodo.23989366
- Blank values are not available in the source table.

## Source
Statistics Canada, Table 35-10-0026-01, Crime severity index and weighted clearance rates, Canada, provinces, territories and census metropolitan areas (2025 data released July 2026). Reshaped by Crime Canada.

## Licence and citation
Underlying data: Statistics Canada Open Licence. This compilation: CC BY 4.0.

Cite as: Crime Canada (2026). Crime Severity Index by province and metro area, Canada 1998-2025 [Data set]. Statistics Canada data. https://statistics.crimecanada.ca/most-dangerous-cities-canada

## Updates
Updated each summer after Statistics Canada releases the new year's data.
