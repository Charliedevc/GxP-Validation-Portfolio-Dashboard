# Publish to GitHub

Recommended repository:

`Charliedevc/GxP-Validation-Portfolio-Dashboard`

## GitHub website

1. Create a new public repository named `GxP-Validation-Portfolio-Dashboard`.
2. Do not initialize it with a README, license, or `.gitignore`.
3. Extract the ZIP package.
4. Open the extracted project folder.
5. In the new GitHub repository, select **Add file → Upload files**.
6. Drag the contents of the project folder into the upload area.
7. Commit with: `Add sanitized Power BI validation portfolio project`

The sanitized PBIX should be added only after completing `power-bi/README.md`.

## Git commands

```powershell
git init
git add .
git commit -m "Add sanitized Power BI validation portfolio project"
git branch -M main
git remote add origin https://github.com/Charliedevc/GxP-Validation-Portfolio-Dashboard.git
git push -u origin main
```
