# New Jersey Title I School Enrollment Analysis

This project looks at New Jersey schools in Title I districts and ranks them by grade 5 to 8 enrollment.

The main goal was to answer two questions:

1. Which New Jersey counties have the highest number of students in grades 5 to 8 within Title I districts?
2. How do schools rank within each Title I district based on their grade 5 to 8 enrollment?

## Project overview

The assignment used three public data sources that were not already in the same format:

- U.S. Department of Education Title I allocations PDF for New Jersey
- New Jersey 2024 to 2025 school enrollment workbook
- New Jersey school and district directory files

Because the files came from different sources, a large part of the project was cleaning and matching the data before creating the final rankings. The Title I source was district-level, so schools were included when their district matched a Title I district with a positive allocation.

## Tools used

- Python
- pandas
- pdfplumber
- requests
- Jupyter Notebook
- Google Looker Studio

## Workflow

The notebook follows this general process:

1. Extract Title I district data from the PDF
2. Keep districts with a positive Title I allocation
3. Load the 2024 to 2025 school enrollment workbook
4. Clean column names and code fields
5. Preserve leading zeroes in county, district, and school codes
6. Use the district directory to connect Title I LEA IDs to New Jersey district codes
7. Merge Title I districts with school-level enrollment data
8. Calculate total enrollment for grades 5, 6, 7, and 8
9. Create county-level and school-level ranking files
10. Build the final dashboard in Google Looker Studio

## Final datasets

The main cleaned dataset is:

```text
title1_schools_5_8_final.csv
```

This file contains school-level records with county, district, school, Title I allocation, and grade 5 to 8 enrollment fields.

The ranking outputs are:

```text
county_rankings_5_8.csv
school_rankings_within_district_5_8.csv
```

`county_rankings_5_8.csv` ranks counties by total grade 5 to 8 enrollment.

`school_rankings_within_district_5_8.csv` ranks schools within each Title I district by grade 5 to 8 enrollment.

## Dashboard

The final dashboard was created in Google Looker Studio using the cleaned ranking files.

Dashboard link:

```text
https://datastudio.google.com/s/su3t6rVxwMs#cd-lmd3vjac4d
```

The dashboard includes:

- Total students in grades 5 to 8
- Total Title I districts included
- Counties represented
- Top counties by grade 5 to 8 enrollment
- County ranking table
- School ranking table within each district
- County and district filters

## Main results

The cleaned dataset shows 219,540 students in grades 5 to 8 across 294 Title I districts.

The top five counties by grade 5 to 8 enrollment were:

1. Essex
2. Hudson
3. Camden
4. Passaic
5. Union

## Files in this project

```text
schools_assignment_python_code.ipynb
title1_schools_5_8_final.csv
county_rankings_5_8.csv
school_rankings_within_district_5_8.csv
Schools_Assignment_Visualization_Report.pdf
schools_assignment_analysis.pdf
```

## Notes

One of the biggest challenges was getting the files to match correctly. The Title I data came from a PDF, the enrollment data came from an Excel workbook, and the directory files used different code formats. I handled this by cleaning each source separately, standardizing the join keys, and checking unmatched records before creating the final output files.

This project focuses on the data cleaning, merging, ranking, and visualization steps needed to turn the raw school data into a dashboard-ready dataset.
