# NHS Healthcare Activity Dashboard

Interactive three-page Power BI dashboard analysing NHS England Hospital
Episode Statistics (HES) Open Data: hospital activity, patient
demographics and specialty performance.

## Screenshots

![Executive Overview](screenshots/01-executive-overview.png.png)
![Healthcare Demographics and Activity](screenshots/02-healthcare-demographics.png)
![Specialty Performance](screenshots/03-specialty-performance.png)

## Key findings (Financial Year 2025/26)

- 22.6M Finished Consultant Episodes (FCE) and 18.5M Finished Admission Episodes (FAE)
- 6.6M emergency episodes, 28.9% of all FCE
- Emergency activity peaks at ages 75-79 (about 0.60M), with a secondary peak at ages 0-4 (about 0.46M)
- General Internal Medicine is the largest specialty by FCE (3.5M) and by emergency activity (2.1M)
- Emergency Medicine has the highest emergency rate at 97.6%
- DNA rate of 5.4% across 150.3M outpatient appointments

## Dashboard pages

1. **Executive Overview:** headline KPIs, emergency activity by age group and monthly FCE trend
2. **Healthcare Demographics and Activity:** emergency and FCE activity by age group, with month and age filters
3. **Specialty Performance:** top 10 specialties by emergency activity and FCE, plus a scrollable matrix of all specialties showing FCE, FAE, emergency activity and emergency rate
   - Some specialty names are shortened on the chart axes to fit (for example "Gastroenterology" appears as "Gastroen..."). Full names are available in the tooltip and the matrix.
 

## Data source

NHS England, Hospital Episode Statistics (HES) Open Data, Monitoring
Module M03 (June 2026 release). The source files contain monthly data
from April 2007 to June 2026. The dashboard analyses Financial Year
2025/26 (April 2025 to March 2026) by default, and the Financial Year
slicer allows other years to be explored. 

Files in `data/`:
- `HES_M03_2627_OPEN_DATA.csv`: monthly totals
- `HES_M03_2627_OPEN_DATA_AGE_GROUPS.csv`: activity by age group
- `HES_M03_2627_OPEN_DATA_TREATMENT_SPECIALTY.csv`: activity by treatment specialty

## Tools and skills

Power BI, Power Query, DAX, data modelling, data validation, dashboard design (NHS-inspired palette, slicers, bookmarks, page navigation)

## Method

- Three CSVs loaded and cleaned in Power Query
- Measures written in DAX (see [docs/measures.md](docs/measures.md))
- Emergency rates shown only where a specialty has 100 or more FCE
- Monthly trend axes start at zero to avoid exaggerating variation
- Emergency and FCE totals reconcile to the nearest thousand across the monthly, age and specialty
  source files for Financial Year 2025/26 (6.55M emergency episodes,
  22.63M FCE)


## Limitations

- Emergency rate is calculated against FCE, not FAE
- Specialties with fewer than 100 FCE show a blank rate
- Figures reflect the published open data and have not been independently audited
- 2026/2027 contains only April to June 2026, so it is a partial year 

## How to use

1. Download `dashboard/NHS_Healthcare_Activity.pbix`
2. Open in Power BI Desktop (free)
3. If prompted, update data source paths to the files in `data/`

## Author

Adekunle Olatunde, [LinkedIn](https://www.linkedin.com/in/adekunle-sunday-olatunde)
