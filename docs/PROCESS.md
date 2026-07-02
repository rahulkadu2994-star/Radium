# Radium — Process Document

**Project:** Radius Geo Targeting (Radium)  
**Document type:** Process Document  
**Version:** 1.0  
**Last updated:** June 26, 2026  

---

## 1. Purpose

This document describes the end-to-end process for using **Project Radium** to convert business delivery areas into Google Ads radius targeting settings. It covers setup, daily operational workflow, internal processing logic, export options, and Google Ads upload procedures.

Radium is an open-source Google Apps Script web application. It does not store uploaded map data on the server; all processing occurs in the browser session unless the user explicitly exports to Google Sheets.

---

## 2. Scope

| In scope | Out of scope |
|----------|--------------|
| KML and CSV map file ingestion | Automated Google Ads API upload |
| Radius circle calculation and comparison | SA360, DV360, and Studio integration (not yet documented) |
| Per-area targeting selection | km-to-mi radius unit conversion (not supported in current code) |
| CSV download and optional Spreadsheet export | Persistent storage of map files in the web app |
| Google Ads Editor and manual UI upload | Official Google product support |

---

## 3. Roles and Responsibilities

| Role | Responsibility |
|------|----------------|
| **Platform administrator** | Deploys the Apps Script web app, configures Maps API key, optional Spreadsheet ID, and default project parameters |
| **Campaign manager / PPC specialist** | Prepares map files, runs Radium, selects targeting settings, and uploads results to Google Ads |
| **Agency operator** | Reuses the same deployed web app instance for multiple clients; exports client-specific CSV files locally |
| **Developer (optional)** | Customizes output format, thresholds, or automates file processing via scheduled scripts |

---

## 4. Prerequisites

Before starting the operational process, ensure the following are in place:

### 4.1 Technical prerequisites

- A deployed Radium web app (see [Section 5 — Deployment Process](#5-deployment-process))
- A valid **Google Maps JavaScript API key** configured in `GlobalPage.html`
- A modern web browser with JavaScript enabled
- Access to [Google Ads](https://ads.google.com) or [Google Ads Editor](https://ads.google.com/home/tools/ads-editor/)

### 4.2 Optional prerequisites

- A copy of the [Radium Spreadsheet template](https://docs.google.com/spreadsheets/d/1yLLgjJkvATAII_jJdAP4cIfqULB1dp99BPCl7zQvC9Q/edit?usp=sharing&resourcekey=0-boJqFBywVR5zYUdTUSOqvw) with `spreadsheetID` configured in `GlobalPage.html`
- Google My Maps account (if creating KML files from scratch)

### 4.3 Input file requirements

**Option A — KML file**

- Exported from Google My Maps or compatible GIS tool
- Contains one or more `Placemark` elements with polygon boundaries
- Each placemark must have a `name` (used as the targeting area identifier; first 3 characters become the area code in the UI)
- Reference format: `samples/sample_map.kml`

**Option B — CSV file**

- Semicolon-delimited format: `latitude;longitude;radius;location_name`
- Radius values include unit suffix (e.g. `1km`, `2km`)
- Suited for point-based locations such as retail stores
- Reference format: `samples/sample_csv.csv`
- Maximum file size: 30 MB (KML and CSV)

---

## 5. Deployment Process

This is a one-time setup process performed by the platform administrator.

```
┌─────────────────────────────────────────────────────────────────┐
│  DEPLOYMENT PROCESS (ONE-TIME)                                  │
├─────────────────────────────────────────────────────────────────┤
│  1. Create Apps Script project at script.google.com             │
│  2. Paste Code.js → Code.gs                                     │
│  3. Create 6 HTML files (Page, GlobalPage, FileUtils,           │
│     HtmlUtils, ShapesUtils, Stylesheet)                         │
│  4. Add Maps JavaScript API key in GlobalPage.html              │
│  5. (Optional) Set spreadsheetID, accountId, campaignName       │
│  6. Deploy as Web App → copy deployment URL                     │
│  7. Share URL with campaign managers                            │
└─────────────────────────────────────────────────────────────────┘
```

### 5.1 Required configuration

| Parameter | File | Description |
|-----------|------|-------------|
| Maps API key | `GlobalPage.html` | Required for map rendering and geometry calculations |

### 5.2 Optional configuration

| Parameter | File | Default | Description |
|-----------|------|---------|-------------|
| `spreadsheetID` | `GlobalPage.html` | Placeholder | Google Sheet for persistent location storage |
| `accountId` | `GlobalPage.html` | Placeholder | Google Ads account ID in CSV output |
| `campaignName` | `GlobalPage.html` | Placeholder | Campaign name in CSV output |
| `intersectionTreshold` | `GlobalPage.html` | `90` | Minimum % of area covered by Threshold Circle |
| `minRadius` | `GlobalPage.html` | `3` | Minimum radius (km) when calculating threshold |
| `radiusUnit` | `GlobalPage.html` | `km` | Unit used in export (mi conversion not supported) |
| `customRadius` | `GlobalPage.html` | `5` | Default custom circle radius (km) |
| `mapCenter` | `GlobalPage.html` | Germany coords | Initial map viewport before upload |

---

## 6. Operational Process Overview

The standard business process consists of six phases:

```
 Phase 1          Phase 2           Phase 3          Phase 4
 Prepare    →    Upload Map    →    Review Areas  →  Select Settings
 Map File         to Radium          on Map            per Area
                                                      │
                                                      ▼
 Phase 6          Phase 5
 Apply to     ←   Export
 Google Ads       Targeting Settings
```

| Phase | Name | Owner | Output |
|-------|------|-------|--------|
| 1 | Map file preparation | Campaign manager | `.kml` or `.csv` file |
| 2 | Upload to Radium | Campaign manager | Areas loaded on interactive map |
| 3 | Review targeting areas | Campaign manager | Validated polygons/circles on map |
| 4 | Select radius settings | Campaign manager | Per-area circle selection |
| 5 | Export targeting settings | Campaign manager | CSV file and/or Spreadsheet update |
| 6 | Apply to Google Ads | Campaign manager | Live radius targeting in campaigns |

---

## 7. Detailed Process Steps

### Phase 1 — Prepare map file

**Objective:** Create a file that defines all business targeting areas.

#### Path A: KML (delivery areas / polygons)

1. Open [Google My Maps](https://mymaps.google.com).
2. Create a new map.
3. Draw polygons for each delivery or service area.
4. Name each placemark clearly (e.g. "Barcelona", "Madrid North").
5. Open the menu (☰) → **Export to KML**.
6. Ensure **KML** format is selected and download the file.

#### Path B: CSV (store locations / point radii)

1. Create a spreadsheet with columns: `latitude`, `longitude`, `radius`, `location_name`.
2. Use semicolon (`;`) as delimiter.
3. Include radius unit in the radius column (e.g. `1km`, `1.5km`).
4. Save as `.csv`.

**Quality checks before upload:**

- [ ] All targeting areas are included
- [ ] Area names are unique and meaningful
- [ ] KML polygons are closed and valid
- [ ] CSV coordinates use decimal degrees (WGS84)
- [ ] File size is under 30 MB

---

### Phase 2 — Upload map to Radium

**Objective:** Load business areas into the Radium web application.

#### KML upload

1. Open the deployed Radium web app URL.
2. Click **Upload KML File**.
3. Select the `.kml` file.
4. Click **Upload**.
5. Wait for the map to render with red polygon overlays.

#### CSV upload

1. Click **Upload CSV File**.
2. Select the `.csv` file.
3. Click **Upload**.
4. Wait for the map to render with red circle overlays (converted from lat/lng/radius).

**System behavior on upload:**

| Step | Action | Component |
|------|--------|-----------|
| 1 | File read in browser | FileReader API |
| 2 | KML parsed to JSON (KML only) | Apps Script `parseXml()` |
| 3 | Placemarks mapped to area codes | `FileUtils.html` |
| 4 | Polygons unioned and drawn on map | `ShapesUtils.html` (JSTS) |
| 5 | Circle metrics calculated for all areas | `populateLocationsMap()` |
| 6 | Area dropdown populated | `HtmlUtils.html` |
| 7 | UI controls enabled | `removeDisabledStatus()` |

**Error handling:**

- Invalid KML format → error message with link to sample file
- Invalid CSV rows → invalid locations removed silently; check browser console
- Parse failure → alert with error message

---

### Phase 3 — Review targeting areas

**Objective:** Verify that uploaded areas match expected business coverage.

1. Use the **Select Targeting Area** dropdown to switch between areas.
2. Confirm each polygon/circle aligns with the intended service boundary.
3. Review **Business Targeting Area** metrics:
   - **Size** — total area in km²
   - **Coordinates** — bounding rectangle center

4. Optionally toggle display shapes to visualize fit:
   - Rectangle (bounding box)
   - Large / Small / Threshold / Custom circles

---

### Phase 4 — Select radius settings

**Objective:** Choose the optimal radius targeting strategy for each business area.

For **each** targeting area in the dropdown:

#### Step 4.1 — Compare circle options

| Circle type | Description | Typical use |
|-------------|-------------|-------------|
| **Threshold Circle** (default) | Smallest radius covering ≥90% of the area | Balanced coverage with minimal waste |
| **Large Circle** | Circumscribes the bounding rectangle | Maximum reach; higher waste |
| **Small Circle** | Inscribed in bounding rectangle | Conservative targeting; may miss edges |
| **Custom Circle** | User-defined radius and draggable center | Manual fine-tuning for specific needs |

#### Step 4.2 — Evaluate metrics

Compare the targeting info table:

| Metric | Meaning | Goal |
|--------|---------|------|
| **Radius** | Circle radius in km | Match business delivery capability |
| **% Intersection** | Business area covered by circle | Maximize (higher = better coverage) |
| **% Waste** | Circle area outside business area | Minimize (lower = less ad spend waste) |
| **Circle Score** | Intersection % − Waste % | Higher score = better balance |

Click **Show Additional Info** for absolute sizes (km²).

#### Step 4.3 — Customize (optional)

- Adjust **Custom radius** slider (1–20 km, step 0.1).
- Enable **Custom Circle** checkbox and drag the circle on the map to reposition center.

#### Step 4.4 — Confirm selection

1. Select one radio button under **Selected Settings**:
   - Large Circle / Small Circle / Threshold Circle / Custom Circle
2. Repeat Steps 4.1–4.4 for **every** area in the dropdown.
3. Default selection per area is **Threshold Circle**.

**Decision guide:**

```
IF maximum coverage needed AND waste acceptable
  → Large Circle

IF conservative targeting AND area is compact
  → Small Circle

IF balanced automated recommendation (recommended default)
  → Threshold Circle

IF specific radius or center required by business rules
  → Custom Circle
```

---

### Phase 5 — Export targeting settings

**Objective:** Generate output files for Google Ads import.

Three export paths are available:

#### Path A — Download CSV (direct)

1. Click **Download Targeting Settings**.
2. Browser downloads `{original-filename}-calculated.csv`.
3. CSV columns: `Account ID`, `Campaign`, `Location`, `Radius`, `Unit`
4. Location format: `{radius}{unit}:{latitude}:{longitude}` (e.g. `5km:41.375597:2.131111`)

#### Path B — Export to Spreadsheet (persistent storage)

1. Ensure `spreadsheetID` is configured in `GlobalPage.html`.
2. Click **Export to Spreadsheet**.
3. Review the preview table in the dialog.
4. Click **Export**.
5. Apps Script writes/updates the **Locations** tab in the linked Spreadsheet.
6. Existing locations not in the current upload are preserved.

#### Path C — Manual reference

Use on-screen metrics to manually enter radius targeting in Google Ads UI (see Phase 6, Path C).

---

### Phase 6 — Apply to Google Ads

**Objective:** Load radius targeting into live or draft Google Ads campaigns.

#### Path A — Google Ads Editor (from downloaded CSV)

1. Open Google Ads Editor.
2. Select the target account.
3. Go to **Account → Import → From file...**
4. Select the `-calculated.csv` file from Phase 5.
5. Review imported location drafts.
6. Click **Review Changes → Keep** to publish.

#### Path B — Google Ads Editor (from Spreadsheet)

1. Open the linked Spreadsheet.
2. Review **Locations** tab for area-to-targeting mapping.
3. Customize account and campaign in **Targeting Settings** tab.
4. Export **Targeting Settings** tab as CSV.
5. Import into Google Ads Editor (same steps as Path A).

#### Path C — Google Ads UI (manual)

1. Open [Google Ads](https://ads.google.com).
2. Navigate to campaign → **Locations**.
3. Select **Radius**.
4. Enter latitude, longitude, and radius from Radium output.
5. Use comma between lat and lng values.
6. Repeat for each targeting area.

---

## 8. Internal Processing Flow

This section describes what Radium computes when a file is uploaded.

```
┌──────────────┐     ┌─────────────────┐     ┌──────────────────┐
│  Input File  │────▶│  Parse & Map    │────▶│  Per-Area Calc   │
│  KML / CSV   │     │  to Polygons    │     │  (for each area) │
└──────────────┘     └─────────────────┘     └────────┬─────────┘
                                                       │
                       ┌───────────────────────────────┘
                       ▼
              ┌─────────────────┐
              │ Bounding        │
              │ Rectangle       │
              └────────┬────────┘
                       │
         ┌─────────────┼─────────────┬─────────────┐
         ▼             ▼             ▼             ▼
   ┌──────────┐ ┌──────────┐ ┌────────────┐ ┌──────────┐
   │  Large   │ │  Small   │ │ Threshold  │ │  Custom  │
   │  Circle  │ │  Circle  │ │  Circle    │ │  Circle  │
   └──────────┘ └──────────┘ └────────────┘ └──────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Metrics:        │
              │ intersection,   │
              │ waste, score    │
              └─────────────────┘
```

### 8.1 Geometry calculations

| Calculation | Method | Library |
|-------------|--------|---------|
| Polygon union | JSTS `union()` | jsts.min.js |
| Intersection area | JSTS intersection + d3 polygon area | jsts, d3-polygon |
| Bounding rectangle | Min/max lat/lng from polygon points | Custom (`getSquareCoords`) |
| Large circle radius | Distance from center to rectangle corner | Google Maps Geometry |
| Small circle radius | Distance from center to rectangle edge | Google Maps Geometry |
| Threshold radius | Iterative search from `minRadius` until intersection ≥ threshold | Custom loop |
| Circle-to-polygon | 720-point approximation | Google Maps `computeOffset` |

### 8.2 Area naming convention

- **KML:** Area code = first 3 characters of placemark name (e.g. "Barcelona" → `Bar`)
- **CSV:** Area code = value in the 4th column (location name)
- Multiple placemarks sharing the same 3-character prefix are grouped into one area

### 8.3 Default selections

- Selected circle type: **Threshold Circle**
- Threshold coverage: **90%** of business area (`intersectionTreshold`)
- Minimum threshold search radius: **3 km** (`minRadius`)

---

## 9. Inputs and Outputs Summary

### 9.1 Inputs

| Input | Format | Example |
|-------|--------|---------|
| KML map file | `.kml` | `sample_map.kml` |
| CSV location file | `.csv` (semicolon-delimited) | `40.4185129;-3.7091723;1km;Madrid Center` |
| Maps API key | String in config | `[INSERT-API-KEY]` |
| Spreadsheet ID | String in config (optional) | Google Sheet document ID |

### 9.2 Outputs

| Output | Format | Destination |
|--------|--------|-------------|
| Calculated CSV | `{filename}-calculated.csv` | Local download |
| Spreadsheet update | Rows in **Locations** tab | Google Sheets |
| Location string | `(5km:41.375597:2.131111)` | CSV / Spreadsheet / Ads Editor |

---

## 10. Exception Handling and Troubleshooting

| Issue | Likely cause | Resolution |
|-------|--------------|------------|
| Map does not load | Missing or invalid Maps API key | Verify key in `GlobalPage.html`; enable Maps JavaScript API in Google Cloud Console |
| KML upload error | Invalid KML structure | Compare against `samples/sample_map.kml` |
| Area missing from dropdown | Name collision on first 3 characters | Use distinct placemark name prefixes |
| Spreadsheet export fails | Invalid or missing `spreadsheetID` | Copy template spreadsheet; update config; verify edit permissions |
| CSV locations removed | Invalid coordinates or radius | Check CSV format; review browser console |
| Threshold circle equals min radius | Area larger than expected | Increase `minRadius` or use Custom Circle |
| Wrong account/campaign in CSV | Placeholder config not updated | Set `accountId` and `campaignName` in `GlobalPage.html` |

---

## 11. Process Controls and Data Handling

| Control | Description |
|---------|-------------|
| **No server-side storage** | Uploaded map files are processed in the browser session only |
| **Client-side export** | CSV download is generated locally; no file stored on server |
| **Spreadsheet merge** | Only selected targeting settings are written; existing unrelated rows preserved |
| **File size limit** | 30 MB maximum for KML and CSV uploads |
| **Reusability** | Same web app deployment can serve multiple clients; each session is independent |

---

## 12. Related Documents

| Document | Status | Description |
|----------|--------|-------------|
| Process Document (this file) | Complete | End-to-end operational and technical process |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Complete | System architecture, components, data flow, integrations |
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Complete | Step-by-step deployment, configuration, and verification |
| [CLOUD_COST.md](./CLOUD_COST.md) | Complete | Cloud services, pricing scenarios, and cost optimization |
| [USER_MANUAL.md](./USER_MANUAL.md) | Complete | End-user guide for campaign managers and operators |
| [CONFIGURATION_GUIDE.md](./CONFIGURATION_GUIDE.md) | Complete | Parameter reference and customization |
| README.md | Existing | User guide and implementation instructions |

---

## 13. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-06-26 | — | Initial process document |
