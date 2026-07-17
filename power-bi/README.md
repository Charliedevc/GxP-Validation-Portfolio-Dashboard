# Add the Sanitized Power BI File

The original PBIX is intentionally excluded because it contains an imported data model based on internal working data.

## Create the public-safe PBIX

1. Open the original dashboard in Power BI Desktop.
2. Open **Transform data**.
3. For each Excel-based query, change the source to:
   `data/GxP Validation Portfolio - Sanitized Source.xlsx`
4. Confirm the queries reference the sanitized tables:
   - `ProjectsTable`
   - `DeliverablesDeliverablesTable`
   - `WeeklyTasksTable`
   - `Table1`
   - `Table13`
5. Apply changes and refresh the complete model.
6. Review all five report pages for names, IDs, paths, titles, filters, tooltips, and hidden content.
7. Save a new file named:
   `GxP Validation Portfolio Dashboard.pbix`
8. Place that new file in this folder.
9. Complete the publication checklist before committing it.

Do not rename or upload the original PBIX as a shortcut. A renamed file can still contain the original embedded model data.
