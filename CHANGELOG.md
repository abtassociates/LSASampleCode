# Changelog

Notable changes to the LSA sample code and sample data. Dates are when the change was merged; see each linked pull request for the full diff.

## 2026-12-14

- HIC runs no longer export old annual rows left in `lsa_Household`, `lsa_Exit`, and `lsa_Calculated`. The `truncate table` statements for them now run for every scope, not just annual. Reported in [#1570](https://github.com/abtassociates/LSASampleCode/issues/1570).
- Step 9.6 (ReportRow 53) no longer depends on the day the report is run. Open OPH enrollments had `getdate()` as their end date, so a HIC run before `ReportStart` dropped them. Reported in [#1541](https://github.com/abtassociates/LSASampleCode/issues/1541).
- `SoftwareName` in `03_01b` is `HIC Online` again. Reported in [#1507](https://github.com/abtassociates/LSASampleCode/issues/1507).
- Regenerated the Sample HIC Output and Temp Tables.

## 2026-09-18

- Steps 10.6, 10.7, and 11.2 (`10 LSACalculated Data Quality.sql`, `11 LSAReport DQ and ReportDate.sql`) scoped a household to the report's CoC by joining on `HouseholdID` alone, so any household member matching the CoC would qualify -- not specifically the head of household. Restricted the join to `RelationshipToHoH = 1`, matching the pattern already used in steps 9.6 and 11.1. Verified this does not change any currently published Sample Output numbers. Reported in [#1518](https://github.com/abtassociates/LSASampleCode/issues/1518). ([#1519](https://github.com/abtassociates/LSASampleCode/pull/1519))

## 2026-09-14

- Fixed `07 LSAExit.sql` step 7.7.1b (`ch_Episodes_exit`) so an isolated ES/SH/Street date can again close its own episode. The v8 rework of step 7.7.1 into 7.7.1a/7.7.1b changed the episode-end join from `>=` to `>` against `episodeStart`, so a single, isolated date could no longer match itself as its own episode end. Step 5.9.1 (`ch_Episodes`), which was not part of that rework, still uses `>=` and was unaffected. Reported in [#1510](https://github.com/abtassociates/LSASampleCode/issues/1510). ([#1515](https://github.com/abtassociates/LSASampleCode/pull/1515))

## 2026-09-11

- `Export.csv` no longer accumulates a row per export run. `vw_hmis_Export` selected from `hmis_Export` with no filter, so every export run appended another row that never got cleaned up; regenerated the Sample Data zips to match. Reported once before in [#1486](https://github.com/abtassociates/LSASampleCode/issues/1486), but that fix only cleaned the existing zip rather than the underlying query, so it recurred. ([#1513](https://github.com/abtassociates/LSASampleCode/pull/1513))

## 2026-08-19

- Sample Data ZIP files (`Sample HMIS Data.zip`, `Sample LSA Output.zip`, `Sample LSA Temp Tables.zip`, `Sample HIC Output.zip`, `Sample HIC Temp Tables.zip`) now contain the CSVs directly instead of wrapping them in a subfolder. ([#1505](https://github.com/abtassociates/LSASampleCode/pull/1505))
- Removed the unused `Step` column from `LSACalculated.csv` and corrected the SSN column order in `LSAReport.csv` (`SSN4Digit` now precedes `SSNNotProvided`); regenerated the Sample HIC and LSA Output data to match. ([#1504](https://github.com/abtassociates/LSASampleCode/pull/1504))

## 2026-08-18

- Regenerated the Sample HIC and LSA Output data to reflect the ReportRow 921 fix below. ([#1503](https://github.com/abtassociates/LSASampleCode/pull/1503))
- Fixed `10 LSACalculated Data Quality.sql` so the bed night date range used for ReportRow 921 no longer extends past `ReportEnd`. ([#1502](https://github.com/abtassociates/LSASampleCode/pull/1502))
