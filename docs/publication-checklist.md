# Publication Checklist

Before making a Power BI repository public:

- [ ] Use only the sanitized workbook in `data/`
- [ ] Replace the PBIX data source with the sanitized workbook
- [ ] Refresh every Power Query table
- [ ] Review every dashboard page, tooltip, slicer, title, and filter
- [ ] Search for employer and client names
- [ ] Search for employee and contractor names
- [ ] Search for real asset IDs, change controls, document IDs, deviations, and ticket numbers
- [ ] Check query names, parameters, file paths, and data-source settings
- [ ] Check hidden pages and hidden fields
- [ ] Confirm no network paths, SharePoint URLs, usernames, or local Windows profile paths remain
- [ ] Save the refreshed file under a new portfolio-safe PBIX filename
- [ ] Reopen the saved PBIX and verify the data again
- [ ] Add one or more screenshots exported from the sanitized dashboard
- [ ] Commit only the sanitized PBIX, sanitized source data, documentation, and screenshots

Power BI imported models can retain data even when the visible source workbook is later replaced. Do not publish the original working PBIX.
