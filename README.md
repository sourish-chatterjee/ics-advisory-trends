# Trends in CISA ICS Security Advisories (2010-2025)

How have industrial control system (ICS) vulnerability advisories changed over time, and which vendors and sectors are affected most?

## Why this matters
ICS and operational technology run power grids, factories and water systems. Understanding which vendors and sectors appear most in public advisories helps defenders decide where to focus attention.

## Data
- Source: [ICS Advisory Project](https://github.com/icsadvprj/ICS-Advisory-Project), a CSV version of CISA ICS advisories. The data is used under the Open Database License (ODbL) v1.0, with credit to the ICS Advisory Project.
- 4,126 advisory entries, 17 columns, covering 2010 to 24 November 2026.
- Each row is one advisory entry (a vendor/product listing within a CISA advisory).
- 2026 is a partial year, so charts cover 2010-2025. There were 479 entries in 2026 up to the data cutoff.

## Approach
1. Loaded the master CSV with pandas and checked its structure.
2. Converted the two date columns to real dates and the CVSS score column to numbers.
3. Found 21 entries with no usable severity score ("Not Applicable" or "Not Assigned"). I kept them and left them out only of severity analysis.
4. Merged 5 vendors written with inconsistent capitalization (819 names became 814).
5. The sector column had 71 different values, because many cells held several sectors and some contained typos. I mapped them to the 16 official CISA sectors plus "Multiple Critical Sectors" and "Unknown" (18 categories) and gave each sector its own row. One entry can therefore count toward several sectors.
6. Checked for duplicate rows (none).

## Key findings

### 1. Advisories grew about 30-fold
![Entries per year](images/entries_per_year.png)

Entries rose from 17 in 2010 to 509 in 2025, with a sharp jump in 2021, a dip to 2023, then a rise to a new high. Entries and distinct advisories moved almost together (433 advisories vs 448 entries in 2021), so the jump reflects more advisories, not advisories being split into more rows. The number of vendors also grew, from 79 in 2020 to 150 in 2025. The data cannot say why. Possible factors include more vendors disclosing, more researchers studying industrial systems, and changes in publishing practice.

### 2. Severity stayed high while volume grew
![Average CVSS score per year](images/avg_severity.png)

From 2017 onward the average CVSS score stayed between about 7.7 and 8.1, and roughly 80% of scored entries were rated High or Critical. So the growth in advisories was not mostly low-risk entries. The early years (2010-2014) have few entries, so their averages are less reliable.

### 3. A few vendors account for much of the total
![Top 10 vendors](images/top_vendors.png)

Siemens has 1,086 entries (about 26% of all entries), followed by Rockwell Automation (274) and Schneider Electric (249). A high count does not mean a vendor is less secure. It may also reflect a larger product range or more thorough disclosure.

### 4. Critical Manufacturing and Energy are affected most
![Entries by sector](images/sectors.png)

Critical Manufacturing (2,242) and Energy (1,641) lead, followed by Water and Wastewater (758). "Multiple Critical Sectors" and "Unknown" are left out of the chart. Sector labels are assigned by CISA per product, so part of this pattern reflects how products are classified.

## Limitations
- Counts are advisory entries, not individual vulnerabilities.
- CVSS scoring methods have changed over time, so older and newer scores may not be perfectly comparable.
- Sector categories were standardized by my own rules (for example, "Oil" counted as Energy, "Pharmaceutical" as Healthcare and Public Health).
- The analysis describes patterns. It does not explain their causes.

## What I'd do next
- Break down severity by vendor and by sector.
- Analyze the most common weakness types (CWE) and how they change over time, using the CWE_Number column.

## Files
- `data/` holds the CSV used.
- `notebooks/` holds the analysis notebook.
- `images/` holds the charts.

## About
Built by [YOUR NAME]. Connect on [LinkedIn](YOUR LINKEDIN LINK).
