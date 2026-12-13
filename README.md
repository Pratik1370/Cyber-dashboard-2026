# Cyber Threat & Risk Intelligence Dashboard

An interactive, single-page dashboard of significant global cyber incidents
(13 Nov – 13 Dec 2026), with four views — **Executive**, **Operational**,
**Governance & Compliance**, and **Threat Intelligence** — cross-filtering,
a comparison panel, an illustrative ACSC Essential Eight maturity panel, and
source references.

It is a static site: just HTML + a data file. No build step, no server code.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The dashboard. Open it or serve it; it loads the data file at runtime. |
| `incidents.xlsx` | **The data.** Edit this in Excel to change what the dashboard shows. |
| `incidents.csv` | Same data as CSV (used automatically if the `.xlsx` can't be read). |

The dashboard reads the data in this order: **`incidents.xlsx` → `incidents.csv` → built-in sample** baked into the page. Whichever it finds first wins; a small line under the title tells you which one is live.

## How "update the Excel → update the dashboard" works

1. Open `incidents.xlsx` in Excel (or Google Sheets / LibreOffice).
2. Add, edit or delete rows. Keep the header row exactly as it is.
3. Save the file (keep the name `incidents.xlsx`).
4. Commit & push to GitHub (or just re-upload the file).
5. Reload the dashboard — it fetches the latest file each time (cache is bypassed), so your changes appear immediately.

### Column reference (header row — don't rename)

| Column | Notes |
|--------|-------|
| `Organisation` | Required. The breached entity. |
| `Region` | `Australia`, `Asia`, `Europe`, `North America`, `Global/Multi` (any text works; these group the charts/tabs). |
| `Sector` | Free text, e.g. `Healthcare`, `Retail`, `Banking`. It's auto-grouped for the charts. |
| `Date` | `YYYY-MM-DD` (Excel dates also work). |
| `Records` | A plain number (people/records affected) or blank. Drives the "biggest incidents" and confirmed-records total. |
| `Records label` | How it's shown, e.g. `~14 million records`. |
| `Alleged` | `yes` if the figure is an unverified attacker/seller claim; blank otherwise. Excluded from confirmed totals and flagged in the UI. |
| `What happened` | Short description of the incident and data exposed. |
| `Vector` | Cause / attack vector, e.g. `Third-party supplier`, `Ransomware`, `DDoS`. Auto-classified into the eight attack patterns. |
| `Actor` | Threat actor / group if known. |
| `Status` | e.g. `Disclosed`, `Investigating`, `Contained`, `Notifying`, `Denied`. Drives severity and open-incident logic. |

Severity (Critical/High/Medium/Low/Unverified) is computed automatically from scale, sector sensitivity and operational impact — you don't set it.

## Publishing on GitHub Pages

1. Create a repo and add these three files at the repo root (or in a `/docs` folder).
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch** → pick your branch and `/ (root)` (or `/docs`).
3. Your dashboard will be live at `https://<username>.github.io/<repo>/`.

> **Note:** the Excel/CSV loading uses `fetch()`, which needs the page to be served over `http(s)` — that's exactly what GitHub Pages does. If you just double-click `index.html` to open it from disk (`file://`), the browser blocks `fetch()` and the dashboard falls back to the built-in sample data. To preview locally, run a tiny web server in the folder, e.g. `python3 -m http.server`, then open `http://localhost:8000`.

## Caveats

- The incident list is **curated, not exhaustive**, and figures are as reported — often provisional.
- The **Executive-posture internal metrics** (MTTD, MTTR, % patched, control effectiveness, overall risk score), the **Essential Eight maturity levels** and the **Governance board** are **illustrative placeholders** showing how an integrated reporting platform would look. Replace them with your own GRC/SIEM/EDR/vulnerability data before presenting them as fact.
- The incident register, charts, severity and attack-pattern analysis are built from the real disclosed events in the data file.
