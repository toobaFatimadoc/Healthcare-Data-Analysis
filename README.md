Healthcare Data Cleaning Project

Cleaning a messy patient-visit dataset in a spreadsheet so it is accurate, consistent and ready for analysis.

Files
File	What it is
healthcare_messy_data.csv	Original raw data: 1,000 rows, 10 columns
Healthcare_data_cleaned.csv	Final cleaned data: 892 rows, 10 columns

Columns: Patient Name, Age, Gender, Condition, Medication, Visit Date, Blood Pressure, Cholesterol, Email, Phone Number.

Problems found in the raw data
108 completely empty rows
892 patient names in lowercase with extra leading and trailing spaces
Missing or invalid values used as placeholders: age 0, blood pressure "0", blank cholesterol, condition, email and phone
Phone numbers stored as a single space instead of blank
Dates in mixed formats (one entry in DD/MM/YYYY among MM/DD/YYYY)
Medication names in all capitals
Cleaning steps
Removed 108 empty rows (1,000 → 892 rows).
Trimmed spaces and converted all 892 names to proper case (for example " david lee " → David Lee).
Replaced invalid or missing values with a clear label instead of fake data:
Age 0 → Not recorded (140 cells)
Blood pressure "0" → Not recorded (153 cells)
Blank cholesterol → Not recorded (200 cells)
Blank condition → Not recorded (177 cells)
Blank email → Not provided (335 cells)
Blank or space-only phone → Not provided (338 cells)
Standardized all 892 visit dates to ISO format YYYY-MM-DD and corrected 1 date entered as DD/MM.
Converted medication names to proper case (for example METFORMIN → Metformin).
Checked for duplicate records after cleaning: 0 found.

In total, 1,343 missing or invalid cells were labelled consistently. Placeholder values like 0 were avoided because they would distort averages.

Tools

Google Sheets / Excel: filters, TRIM, PROPER, Find and Replace, Data cleanup → Remove duplicates.

Author

Dr. Tooba Fatima, DPT · 
