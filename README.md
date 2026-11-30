# APOYO resource map: putting it online

`index.html` is the whole site. `resources.csv` is the sheet layout it reads.

## 1. Make the team's Google Sheet
1. Import `resources.csv` into a new Google Sheet (File → Import). This becomes the master list; teams add rows here.
2. Rules for each row:
   - `category`: `mental-health`, `legal`, or `health-family`
   - `access`: `in-person` (shown as a pin) or `remote` (listed only)
   - `lat` / `lng`: needed for a pin. Get them from the free Census geocoder (geocoding.geo.census.gov) or Google Maps (right-click → copy coordinates).
   - `languages`: codes separated by `;`, e.g. `en; es; fr`
   - `_en` / `_es` columns: English and Spanish text. If the Spanish is blank, the English shows.
3. File → Share → **Publish to web** → that sheet → **CSV** → copy the link.

## 2. Connect it
In `index.html`, find `const CONFIG={sheetCsvUrl:""}` and paste the link between the quotes.
If the Sheet can't be reached, the site shows the built-in copy of the data instead.

## 3. Host it free on GitHub Pages
1. Create a GitHub repository (e.g. `apoyo-map`) and upload `index.html`.
2. Settings → Pages → Source: deploy from branch `main`, folder `/ (root)` → Save.
3. After a minute or two the site is live at `https://<username>.github.io/apoyo-map/`.

Once it's on GitHub Pages, real street maps (OpenStreetMap) load automatically. The Claude preview can't load outside images, so it draws its own neighborhood outlines instead.

## Questions for the team before launch
- DWDC: confirm who qualifies for Maternal & Family Wellness, and which address to show (the sheet lists both 715 W 179th St and 519 W 189th St).
- NYLAG phone: the sheet shows both 212-613-500 and 212-613-5000. The site uses 212-613-5000.
- NMPP ZIP codes (10026–10039) cover Harlem/East Harlem, not Washington Heights.
- YoungLives NYC had no details, so it's left off.
- Have someone check every Spanish line.
