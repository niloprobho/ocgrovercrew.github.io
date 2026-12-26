[README.md](https://github.com/user-attachments/files/36874517/README.md)
# Google Sheets Live Website

This is a responsive GitHub Pages website that reads a published Google Sheets CSV.

## Publish on GitHub Pages

1. Create a **public** repository named `niloprobho.github.io` on GitHub.
2. Upload `index.html` to the repository root and commit it to the `main` branch.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
5. Wait for deployment, then visit https://niloprobho.github.io/.

## Live data

The page reads the published CSV URL configured in `index.html` and refreshes every 60 seconds. Visitors can also press Refresh. Google may take a short time to republish spreadsheet edits.

## Important privacy note

The published CSV and the GitHub Pages website are public. Publish only information that is safe for anyone to see. Do not place passwords, private contact details, or confidential records in the sheet.

## Customisation

Change the page heading in the `<h1>` element in `index.html`. The table headings and columns are detected automatically from the first row of the CSV.
