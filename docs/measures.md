## DAX measures

| Measure | Purpose | Formula |
|---------|---------|---------|
| Total FCE | Finished Consultant Episodes (headline) | `SUM(HES_Totals[APC_Finished_Consultant])` |
| Total FAE | Finished Admission Episodes (headline) | `SUM(HES_Totals[APC_Finished_Admission_Episodes])` |
| Age Emergency | Emergency episodes by age group | `SUM(HES_Age[EMERGENCY])` |
| Age FCE | FCE by age group | `SUM(HES_Age[FCE])` |
| Emergency Activity | Emergency episodes (headline) | `SUM(HES_Totals[APC_Emergency])` |
| Specialty FCE | FCE by specialty | `SUM(HES_Specialty[FCE])` |
| Specialty FAE | FAE by specialty | `SUM(HES_Specialty[FAE])` |
| Specialty Emergency | Emergency episodes by specialty | `SUM(HES_Specialty[EMERGENCY])` |
| Specialty Emergency Rate | Emergency share of FCE | `DIVIDE([Specialty Emergency], [Specialty FCE], 0)` |
| DNA Appointments | Appointments where the patient did not attend | `SUM(HES_Totals[Outpatient_DNA_Appointment])` |
| Total Outpatient Appointments | All outpatient appointments | `SUM(HES_Totals[Outpatient_Total_Appointments])` |
| DNA Rate | DNAs as a share of all outpatient appointments | `DIVIDE([DNA Appointments], [Total Outpatient Appointments], 0)` |
| Specialty Emergency Rate (Reportable) | Emergency rate shown only where FCE is 100 or more, to avoid unstable percentages on small volumes | `IF([Specialty FCE] >= 100, DIVIDE([Specialty Emergency], [Specialty FCE], 0))` |


## Calculated column

| Column | Table | Definition |
|--------|-------|------------|
| Age_Band_Display | HES_Age | `HES_Age[Age_Band_Grouped]` (display label for age groups) |


## Key calculations

**Emergency rate** = Emergency activity / FCE. Overall for 2025/26 this
is 28.9% (6,551,316 / 22,634,876). Headline totals come from the monthly
totals table; age and specialty breakdowns come from their own source
files, and the totals reconcile to the nearest thousand across all three. 

**Reportable rate:** the emergency rate is displayed only for specialties
with 100 or more FCE in the selected period. Below that threshold the value
is blank, because rates on very small volumes are unreliable. The overall
28.9% passes the threshold and displays normally.


## Data preparation

- Three source files combined in Power Query: monthly activity, age
  groups and treatment specialty.

- Age groups sorted using a numeric sort column, with Unknown last.

## Notes and limitations

- Source files cover April 2007 to June 2026; the dashboard filters to
  Financial Year 2025/26 using the Financial Year slicer.
- Emergency is compared with FCE, not FAE.
- Specialties with fewer than 100 FCE show a blank rate (for example
  Paediatric Thoracic Surgery: 27 FCE, 0 emergency).
- 2026/27 contains only April to June 2026.

