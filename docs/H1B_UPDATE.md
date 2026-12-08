# H-1B Sponsor Search: yearly data update

The page at `/h1b/` reads everything from `h1b/data.json`. Nothing else needs to change when the data is refreshed.

## When

Once a year, after the federal fiscal year ends (September 30) and USCIS publishes the full year in the H-1B Employer Data Hub, usually a few months later.

## Steps

1. Open the USCIS H-1B Employer Data Hub, pick only the new fiscal year, no other filters, and click **Download to Excel**.
2. Give the file to Claude and ask it to rebuild `h1b/data.json` for the new year.
3. Commit the new `h1b/data.json`. Netlify redeploys automatically.

## data.json fields

- `fy`: fiscal year shown on the page (for example 2026)
- `period`: the months it covers (for example "October 2025 – September 2026")
- `downloaded`: when the file was downloaded (for example "December 2026")
- `staleAfter`: date (YYYY-MM-DD) after which the page shows an "may be out of date" notice; set it about 15 months after the download
- `industries`: NAICS sector labels
- `rows`: one array per employer location:
  `[name, city, state, industryIndex, newApproved, newDenied, changeOfEmployerApproved, changeOfEmployerDenied, allApproved, allDenied]`

"All" sums the six USCIS petition types: new employment, continuation, change with same employer, new concurrent, change of employer and amended.
