# Task 01 - Inventory Lab Assets

## Input
- practice-data.csv (24 rows) - fictional practice input
- dataset-guide.csv - column meaning ku
- validation-template.csv - validation ku

## Output
- asset_register.csv - 3 assets mattum
- validation.csv - 3 validation cases

## Assumptions
1. Owner column practice-data.csv la illa, so owner ah "Not supplied" nu vachiruken. Synthetic owner create pannala.
2. Asset = asset column la iruka unique value (LAB-01, LAB-02, LAB-03)
3. Ella data um fictional, real client illa.

## Workflow
practice-data.csv -> count rows + check missing/duplicates -> group by asset -> asset_register.csv -> validation checks -> validation.csv

## Limitations
- Owner, Location details input la illa, so register la add pannala.
- Ithu real audit illa, simulated lab audit than.
