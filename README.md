# Day-1 care planning after hip fracture surgery — research dashboard

A static, public version of the project dashboard. It works on GitHub Pages or any web host: one `index.html`, a local copy of d3, and 19 small CSV files in `data/`.

## What is (and is not) in this folder
- **Included:** aggregate results only, such as AUROC, calibration groups, decision curves, subgroup accuracy, cohort counts and literature comparisons. Counts under 11, and values that would reveal them, are masked.
- **Invented patients:** the 24 ward beds and 3 example cards. They were made up from hand-written clinical rules and scored privately; they are not real records.
- **Not included:** MIMIC-IV or MOVER patient-level data, derived patient tables, trained models, model weights or any code that scores patients. These stay with credentialed users under the PhysioNet licence.

## Publish on GitHub Pages
1. Create a public repository (for example `hipfx-day1-board`) and add every file in this folder at the repository root.
2. In the repository, go to **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, then `main` and `/ (root)`.
3. The site appears at `https://<your-username>.github.io/<repo-name>/` after a minute or two.
4. Edit the "Code and contact" line near the end of `index.html` (search for `REPLACE`) to add the repository link and the citation.

## Preview locally
Run `python3 -m http.server` in this folder, then open http://localhost:8000. The page loads its data with `fetch`, so opening the file directly from disk will not work.

## Updating
Replace a CSV in `data/` with the same columns and push. The page reads the files each time it loads.

## Licence
Choose licences before publishing, for example MIT for the page code and CC BY 4.0 for the aggregate figures. d3 is ISC-licensed (© Mike Bostock).
