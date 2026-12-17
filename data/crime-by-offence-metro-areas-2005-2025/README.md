# Police-reported crime by offence, Canada's 40 metro areas, 2005-2025

Selected offences from Statistics Canada's police-reported crime data, for Canada, the 13 provinces and territories, and the 40 census metropolitan areas (CMAs), 2005 to 2025: incidents, rate per 100,000 population, and persons charged.

**Offences:** impaired driving (total, alcohol, drugs, alcohol and drugs), shoplifting $5,000 or under, motor vehicle theft, extortion, fraud, identity fraud, flight from police (dangerous operation evading police), firearms (use, discharge, pointing), and all Criminal Code violations excluding traffic (for context).

## Files
| File | Rows | What it is |
|---|---|---|
| `canada-crime-by-offence-metro-areas-2005-2025.csv` | 11,392 | Long format: year, geography, geo_code, geo_type, offence, ucr_code, incidents, rate_per_100k, persons_charged |
| `metro-areas-offence-rates-2025.csv` | 40 | One row per metro area: 2025 rate and change vs 2024 for each offence |

## Headline numbers (2025)
- Shoplifting: 208,941 incidents, the highest since the series began in 1998 (rate 501.6, +11.4%). Thunder Bay highest (2,725.7 per 100,000).
- Flight from police: 13,511 incidents, a record. Moncton highest (202.3).
- Impaired driving: rate 161.8, the lowest on record. Abbotsford-Mission highest (315.5).
- Motor vehicle theft: rate 200.8, the lowest on record, 27% fewer thefts than the 2023 peak.
- Extortion: 12,132 incidents, about 4 times 2015.

## Notes
- Ottawa-Gatineau is the whole CMA (Ontario and Quebec parts combined). Some CMAs (for example Red Deer, Lethbridge, Nanaimo, Chilliwack, Kamloops, Drummondville, Fredericton, Belleville-Quinte West) start in later years.
- Impaired driving and flight-from-police laws changed in December 2018; compare from 2019 on.
- Halifax shoplifting counts from 2014 to 2020 look under-recorded; avoid long-term comparisons there.
- Police-reported data only count incidents known to police.

## Source and licence
Source: Statistics Canada, Table 35-10-0177-01, Incident-based crime statistics, by detailed violations, Canada, provinces, territories, Census Metropolitan Areas and Canadian Forces Military Police. DOI: https://doi.org/10.25318/3510017701-eng. Contains information licensed under the Statistics Canada Open Licence.

Compiled by Crime Canada (https://statistics.crimecanada.ca). This compilation is released under **CC BY 4.0**. Please cite: *Crime Canada (2026). Police-reported crime by offence, Canada's 40 metro areas, 2005-2025. Data: Statistics Canada Table 35-10-0177-01.*

Interactive tables: https://statistics.crimecanada.ca/learn/violations/impaired-driving, /learn/violations/theft-under-5000, /learn/violations/flight-from-police, /learn/violations/extortion, /learn/violations/motor-vehicle-theft, /crime-changes
