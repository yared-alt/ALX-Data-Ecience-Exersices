README
 · MD
# Cleaning US Supply Chain Emission Factors
 
A data cleaning exercise: turning an inconsistently structured CSV of greenhouse gas emission factors for US industries and commodities into a tidy, analysis-ready Excel table.
 
## Files
 
| File | Description |
|---|---|
| `Supply_chain_emission_factors_US_industries_commodities_student_version_1_.csv` | Raw input data |
| `Cleaned-Supply_chain_emission_factors_US_industries_commodities_student_version.xlsx` | Cleaned output |
 
## The problem
 
The raw file has 264 data rows in three different layouts:
 
| Layout | Rows | What was wrong |
|---|---|---|
| Correct columns | 232 | Nothing structural |
| Whole record in the first column, separated by `~` | 20 | The other six columns were empty |
| Several fields packed into the second column, separated by `\|` | 12 | Values were split unevenly across columns |
 
 
## What I did
 
- Split the `~` and `|` delimited records into their proper fields
- Arranged all records into the same seven columns
- Stored the three emission factor columns as numbers
- Simplified the unit column header and values to `kg`

