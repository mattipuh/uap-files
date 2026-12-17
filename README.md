# UAP files — dashboard and document catalog

A browsable index of 446 declassified US government UAP/UFO documents (releases 1–9 and earlier bundles).

- `index.html` — map dashboard: each incident pinned on a globe, with filters by outcome, category, year and country.
- `catalog.html` — searchable table of every document (`catalog.csv` has the same data).
- `docs/` — the documents, as reduced-size copies (PDFs recompressed at 72 dpi for web use).

## Read this first
- **Descriptions, outcomes and map positions were produced by AI** reading the documents. Large scans were only sampled, and many map positions are approximate (dashed rings on the globe). Check the document itself before relying on any detail.
- **"Unresolved" means the document leaves the object unidentified.** It is not a conclusion about what it was.
- **The PDFs here are reduced-size copies.** For full-quality scans, use the original public releases.
- Videos are not included in this version.

## Source and reuse
The documents come from the U.S. Department of War's PURSUE release database, https://www.war.gov/UFO/ (releases published from May 2026), and were issued by DOW and other agencies (FBI, CIA, NASA, FAA, DOE, State and others). The war.gov Privacy & Security page says information on the site is public and may be distributed or copied unless otherwise specified, and asks for appropriate credit. Some documents may contain third-party material; check the original release for restrictions. This project is not affiliated with the U.S. government.

## Use
Open `index.html` in a browser, or serve the folder with any static host (for example GitHub Pages). All links are relative, so keep the folder structure as it is.

## Voyager tracker
`voyager/index.html` is a 3D model of the solar system showing where Voyager 1 and 2 are today. Positions come from NASA JPL Horizons and news from NASA's Voyager feed; `.github/workflows/voyager-update.yml` runs `voyager/update_voyager.py` daily to refresh `voyager/data.json`. Planet positions are computed in the page with Astronomy Engine. The heliosphere shape is illustrative.
