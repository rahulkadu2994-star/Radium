# Radium — User Manual

**Project:** Radius Geo Targeting (Radium)  
**Document type:** User Manual  
**Version:** 1.0  
**Last updated:** June 26, 2026  

---

## 1. Introduction

### 1.1 What is Radium?

**Project Radium** helps you convert your business delivery areas into **Google Ads radius targeting** settings. Instead of manually guessing city or postal code targets, you upload a map of where you actually operate, review recommended radius circles, and export settings ready for Google Ads.

**Disclaimer:** This is not an official Google product.

### 1.2 Who should use this manual?

This guide is for **campaign managers**, **PPC specialists**, and **agency operators** who use the Radium web app to build geo targeting — not for developers deploying the tool.

For deployment and setup, see [DEPLOYMENT.md](./DEPLOYMENT.md).

### 1.3 What you need before you start

| Requirement | Description |
|-------------|-------------|
| Radium web app URL | Provided by your administrator after deployment |
| Map file | A `.kml` or `.csv` file describing your targeting areas |
| Google Ads access | To apply exported targeting (Editor or web UI) |
| Modern browser | Chrome, Edge, or Firefox recommended |

### 1.4 Video tutorials

| Resource | Link |
|----------|------|
| How to use Radium | [Demo video (YouTube)](https://www.youtube.com/watch?v=lqigxOS2ReQ) |
| Implementation / deployment | [Implementation guide (YouTube)](https://www.youtube.com/watch?v=TdX9EifPln0) |

---

## 2. Quick Start (5 minutes)

If you already have a map file, follow these steps:

1. Open your **Radium web app URL** in a browser.
2. Click **Upload KML File** or **Upload CSV File**.
3. Select your file and click **Upload**.
4. Use the **Select Targeting Area** dropdown to review each area.
5. Choose a **Selected Settings** option (Threshold Circle is selected by default).
6. Click **Download Targeting Settings** to save a CSV file.
7. Import the CSV into **Google Ads Editor** (see Section 9).

---

## 3. Understanding the Interface

When you open Radium, the screen is divided into two main areas:

```
┌─────────────────────────────────────────────────────────────────────┐
│  Project Radium          [Upload KML File]  [Upload CSV File]       │
├──────────────────────────────┬──────────────────────────────────────┤
│                              │  Select Targeting Area    [dropdown] │
│                              │  ───────────────────────────────── │
│         MAP                  │  Business Targeting Area           │
│    (Google Map view)         │  Display Shape         [checkboxes]  │
│                              │  Targeting info          [table]     │
│                              │  [Export to Spreadsheet]           │
│                              │  [Download Targeting Settings]     │
└──────────────────────────────┴──────────────────────────────────────┘
```

### 3.1 Header buttons

| Button | Purpose |
|--------|---------|
| **Upload KML File** | Upload a polygon map exported from Google My Maps |
| **Upload CSV File** | Upload store locations with lat, lng, and radius |

### 3.2 Control panel sections

| Section | What it shows |
|---------|---------------|
| **Select Targeting Area** | Dropdown to switch between business areas in your file |
| **Business Targeting Area** | Size (km²) and center coordinates of the selected area |
| **Display Shape** | Checkboxes to show/hide circles and bounding rectangle on the map |
| **Targeting info** | Comparison table of radius options with metrics |
| **Export buttons** | Save your selections to CSV or Google Spreadsheet |

> **Note:** All controls except the upload buttons are disabled until you successfully upload a map file.

---

## 4. Prepare Your Map File

You need one of two file types. Choose based on how your business areas are defined.

### 4.1 Option A — KML file (delivery areas / polygons)

**Best for:** Delivery zones, service areas, irregular boundaries drawn on a map.

#### Create a KML file with Google My Maps

1. Go to [mymaps.google.com](https://mymaps.google.com).
2. Click **Create a new map**.
3. Use drawing tools to outline each delivery or service area as a **polygon**.
4. Click each shape and give it a **clear name** (e.g. "Barcelona", "Madrid North").
5. Open the menu (☰) on the left panel.
6. Select **Export to KML/KMZ**.
7. Ensure **KML** is selected (not KMZ if you prefer plain KML).
8. Choose **Export as single layer** or entire map, then download.

#### KML naming tips

- Use **distinct names** for each area — the tool uses the **first 3 characters** as the area code in the dropdown (e.g. "Barcelona" → `Bar`, "Madrid" → `Mad`).
- Avoid names that share the same first 3 letters (e.g. "Barcelona" and "Bar Harbor" both become `Bar`).

#### Sample file

See `samples/sample_map.kml` in the project repository for a valid example with Barcelona, Madrid, and Sevilla polygons.

---

### 4.2 Option B — CSV file (store locations / point radii)

**Best for:** Retail stores, branch locations, or any point-based targeting with a known radius.

#### CSV format

Use **semicolon** (`;`) as the delimiter:

```
latitude;longitude;radius;location_name
```

| Column | Description | Example |
|--------|-------------|---------|
| Latitude | Decimal degrees (WGS84) | `41.3755972` |
| Longitude | Decimal degrees (WGS84) | `2.1311113` |
| Radius | Distance with unit suffix | `4km`, `1.5km`, `2km` |
| Location name | Area identifier (groups rows) | `Barcelona` |

#### Example

```
40.4185129;-3.7091723;1km;Madrid Center
40.430841;-3.708254;1km;Madrid Center
41.3755972;2.1311113;4km;Barcelona
```

Multiple rows with the same **location name** are grouped into one targeting area.

#### Sample file

See `samples/sample_csv.csv` in the project repository.

---

### 4.3 File limits

| Limit | Value |
|-------|-------|
| Maximum file size | 30 MB |
| Supported formats | `.kml`, `.csv` |

---

## 5. Upload Your Map

### 5.1 Upload a KML file

1. Click **Upload KML File** in the header.
2. In the dialog, click **Choose File** and select your `.kml` file.
3. Click **Upload**.
4. Wait for the spinner to finish — processing may take a few seconds for large files.
5. Your areas appear as **red polygons** on the map.
6. The control panel becomes active.

**If upload fails:** An error message appears with a link to the sample KML file. Check that your file matches the expected structure.

---

### 5.2 Upload a CSV file

1. Click **Upload CSV File** in the header.
2. Select your `.csv` file.
3. Click **Upload**.
4. Your locations appear as **red circle polygons** on the map.
5. The control panel becomes active.

**If some areas are missing:** Check that latitude, longitude, and radius values are valid. Invalid rows may be skipped silently — open the browser console (F12) for details if needed.

---

## 6. Review Targeting Areas

### 6.1 Switch between areas

1. Open the **Select Targeting Area** dropdown.
2. Choose an area code (e.g. `Bar`, `Mad`, `Sev` for KML files).
3. The map recenters on that area.
4. Metrics in the panel update for the selected area.

Repeat for **every area** before exporting — each area has its own circle selection.

---

### 6.2 Business Targeting Area info

For the selected area, review:

| Field | Meaning |
|-------|---------|
| **Size** | Total area of your business zone in km² |
| **Coordinates** | Center point of the bounding area (lat, lng) |

Use this to confirm the uploaded shape matches your expected service boundary.

---

### 6.3 Display shapes on the map

Enable checkboxes under **Display Shape** to visualize options:

| Shape | Color | Description |
|-------|-------|-------------|
| **Rectangle** | Gray | Bounding box around the targeting area |
| **Large Circle** | Gray | Largest circle enclosing the rectangle |
| **Threshold Circle** | Gray | Recommended circle (≥90% area coverage by default) |
| **Small Circle** | Gray | Smallest circle inscribed in the rectangle |
| **Custom Circle** | Gray | Your manually adjusted circle (draggable) |

You can enable multiple shapes at once to compare visually.

---

## 7. Choose Radius Targeting Settings

For each targeting area, select **one** circle type to use in your Google Ads export.

### 7.1 Circle types explained

| Circle type | When to use |
|-------------|-------------|
| **Threshold Circle** *(default)* | Best balance — covers at least 90% of your area with minimal excess radius |
| **Large Circle** | Maximum reach; accepts more wasted ad impressions outside your area |
| **Small Circle** | Conservative targeting; may miss customers at the edges of your area |
| **Custom Circle** | When you need a specific radius or center based on business rules |

---

### 7.2 Understanding the metrics table

The **Targeting info** table compares all four circle types:

| Metric | What it means | Goal |
|--------|---------------|------|
| **Radius** | Circle radius in kilometers | Match your actual delivery capability |
| **% Intersection** | Percent of your business area inside the circle | Higher is better |
| **% Waste** | Percent of the circle outside your business area (relative to your area size) | Lower is better |
| **Circle Score** | Intersection % minus Waste % | Higher score = better fit |

Click **Show Additional Info** to reveal:

| Metric | What it means |
|--------|---------------|
| **Circle Size** | Total area of the circle in km² |
| **Intersection Size** | Area of your business zone covered in km² |
| **Waste Size** | Area of the circle not in your business zone in km² |

---

### 7.3 Select your targeting setting

1. Review the metrics table for the current area.
2. Under **Selected Settings**, click the **radio button** for your chosen circle type:
   - Large / Small / Threshold / Custom
3. The selection is saved for that area automatically.

> **Important:** Repeat this for **every area** in the dropdown. Export includes only your selected setting per area.

---

### 7.4 Customize the Custom Circle

To fine-tune a custom radius:

1. Check **Custom Circle** under Display Shape to show it on the map.
2. Drag the **Select custom radius** slider (range: 1–20 km, step 0.1 km).
3. Watch the metrics update in the **Custom** column.
4. To move the circle center: enable Custom Circle, then **drag the circle** on the map.
5. Select the **Custom** radio button under **Selected Settings** when satisfied.

---

### 7.5 Decision guide

```
Need maximum coverage and can accept wasted spend?
  → Choose Large Circle

Need tight, conservative targeting?
  → Choose Small Circle

Want an automated balanced recommendation? (recommended)
  → Choose Threshold Circle (default)

Have a specific radius or center from business rules?
  → Choose Custom Circle
```

**Tip:** Compare **Circle Score** across columns — the highest score indicates the best intersection-to-waste balance.

---

## 8. Export Targeting Settings

After selecting settings for all areas, export using one of two methods.

### 8.1 Download CSV (most common)

1. Click **Download Targeting Settings** at the bottom of the control panel.
2. Your browser downloads a file named `{your-original-filename}-calculated.csv`.
3. The file contains one row per targeting area with:
   - Account ID
   - Campaign name
   - Location string (radius, lat, lng)
   - Radius value
   - Unit (km)

**Example output row:**

```
123-456-7890,My Campaign,5km:41.375597:2.131111,5,km
```

Account ID and campaign name are set by your administrator in the app configuration. Ask your admin if these show placeholder values.

---

### 8.2 Export to Google Spreadsheet (optional)

Available only if your administrator configured a linked Spreadsheet.

1. Click **Export to Spreadsheet**.
2. Review the preview table showing Location, Radius, Latitude, and Longitude.
3. Click **Export**.
4. Wait for the confirmation message with a link to the Spreadsheet.
5. Open the **Locations** tab in the Spreadsheet to see stored settings.

The Spreadsheet preserves previously saved locations that are not in your current upload.

---

## 9. Apply Settings in Google Ads

Radium generates targeting data — you apply it in Google Ads using one of three methods.

### 9.1 Method A — Google Ads Editor (from downloaded CSV)

Recommended for bulk updates.

1. Download the CSV from Radium (Section 8.1).
2. Open [Google Ads Editor](https://ads.google.com/home/tools/ads-editor/).
3. Select your account.
4. Go to **Account → Import → From file...**
5. Select your `-calculated.csv` file.
6. Review the imported location drafts in your campaigns.
7. Click **Review Changes → Keep** to publish.

---

### 9.2 Method B — Google Ads Editor (from Spreadsheet)

For teams using the optional Spreadsheet workflow.

1. Export from Radium to Spreadsheet (Section 8.2).
2. Open the linked Spreadsheet.
3. Review the **Locations** tab for area-to-targeting mappings.
4. Open the **Targeting Settings** tab.
5. Set the account and campaign where radius targeting should apply.
6. Export the **Targeting Settings** tab as CSV.
7. Import into Google Ads Editor:
   - **Account → Import → From file...**
   - **Review Changes → Keep**

Spreadsheet template: [Radium template](https://docs.google.com/spreadsheets/d/1yLLgjJkvATAII_jJdAP4cIfqULB1dp99BPCl7zQvC9Q/edit?usp=sharing&resourcekey=0-boJqFBywVR5zYUdTUSOqvw)

---

### 9.3 Method C — Google Ads web UI (manual)

For a small number of locations.

1. Open the downloaded CSV from Radium.
2. Go to [Google Ads](https://ads.google.com).
3. Navigate to your campaign → **Locations**.
4. Click **Add locations** → choose **Radius**.
5. Enter **latitude**, **longitude**, and **radius** from your Radium export.
6. Use a **comma** between latitude and longitude when entering coordinates.
7. Repeat for each targeting area.

---

## 10. Complete Workflow Examples

### 10.1 Example: Restaurant delivery zones (KML)

**Scenario:** A restaurant chain delivers to three custom zones drawn on Google My Maps.

| Step | Action |
|------|--------|
| 1 | Export delivery polygons from My Maps as KML |
| 2 | Upload KML in Radium |
| 3 | Select each zone from the dropdown |
| 4 | Keep **Threshold Circle** (default) for balanced coverage |
| 5 | Download CSV |
| 6 | Import into Google Ads Editor |

---

### 10.2 Example: Retail store locations (CSV)

**Scenario:** A retailer has five stores, each with a 2 km targeting radius.

| Step | Action |
|------|--------|
| 1 | Create CSV: `lat;lng;2km;Store Name` for each store |
| 2 | Upload CSV in Radium |
| 3 | Review each store area on the map |
| 4 | Adjust with **Custom Circle** if 2 km needs fine-tuning |
| 5 | Download CSV |
| 6 | Import into Google Ads Editor |

---

### 10.3 Example: Agency managing multiple clients

**Scenario:** An agency uses one Radium deployment for all clients.

| Step | Action |
|------|--------|
| 1 | Client provides KML or CSV of their service areas |
| 2 | Upload in Radium (no data is stored on the server) |
| 3 | Configure circle selections per area |
| 4 | Download CSV locally |
| 5 | Import into the client's Google Ads account via Ads Editor |

Each session is independent — upload, export, and close. No client data persists in the web app.

---

## 11. Tips and Best Practices

| Tip | Why |
|-----|-----|
| Name KML placemarks clearly | Easier to identify areas in the dropdown |
| Use distinct name prefixes | Avoids collision on 3-character area codes |
| Review every area before export | Each area needs its own **Selected Settings** choice |
| Start with Threshold Circle | Good default for most delivery businesses |
| Compare Circle Score | Quick way to pick the best automated option |
| Use Ads Editor for bulk import | Faster and less error-prone than manual entry |
| Keep a copy of your exported CSV | Audit trail for targeting decisions |
| Refresh the page sparingly | Each page load uses a Maps API session |

---

## 12. Troubleshooting

### 12.1 Map and page issues

| Problem | What to try |
|---------|-------------|
| Map is blank | Contact your administrator — Maps API key may be missing or invalid |
| "Google Maps did not load correctly" | Refresh once; if persistent, contact administrator |
| Controls stay grayed out | Upload a valid KML or CSV file first |

---

### 12.2 Upload issues

| Problem | What to try |
|---------|-------------|
| KML format error | Compare your file with `samples/sample_map.kml` |
| Area missing from dropdown | Check placemark names; ensure unique first 3 characters |
| CSV rows ignored | Verify semicolon delimiter and valid lat/lng/radius format |
| Upload spinner never stops | Try a smaller file; check browser console (F12) |

---

### 12.3 Export issues

| Problem | What to try |
|---------|-------------|
| CSV shows placeholder account/campaign | Ask administrator to set `accountId` and `campaignName` |
| Spreadsheet export fails | Confirm administrator configured `spreadsheetID` and has edit access |
| Download does nothing | Check browser pop-up/download blocker settings |

---

### 12.4 Google Ads import issues

| Problem | What to try |
|---------|-------------|
| Import rejected in Ads Editor | Verify CSV column format matches Ads Editor requirements |
| Wrong locations applied | Confirm account and campaign in CSV match your target |
| Manual entry fails | Use comma between lat and lng; radius in km |

---

## 13. Frequently Asked Questions

**Q: Does Radium save my map file?**  
A: No. Your file is processed in your browser session only. Nothing is stored on the server unless you use **Export to Spreadsheet**.

**Q: Can I upload both KML and CSV in the same session?**  
A: Upload one file at a time. A new upload replaces the current session data.

**Q: What is the default selected circle?**  
A: **Threshold Circle** — the smallest radius covering at least 90% of your business area.

**Q: Can I use miles instead of kilometers?**  
A: Not in the current version. Radius unit is kilometers only.

**Q: How many areas can I upload?**  
A: There is no hard limit in the UI, but very large files (many complex polygons) may slow the browser. The stated file size limit is 30 MB.

**Q: Who do I contact for the web app URL or API errors?**  
A: Contact your organization's Radium administrator (who deployed the Apps Script project).

**Q: Is my data shared with other users of the same Radium URL?**  
A: No. Each browser session is independent. The tool does not store uploaded maps centrally.

---

## 14. Glossary

| Term | Definition |
|------|------------|
| **Business Targeting Area** | The geographic zone where your business operates or delivers |
| **Placemark** | A named feature in a KML file (typically a polygon) |
| **Threshold Circle** | Auto-calculated circle covering ≥90% of your business area |
| **Intersection** | Portion of your business area inside a radius circle |
| **Waste** | Portion of the radius circle outside your business area |
| **Circle Score** | Intersection % minus Waste % — higher is better |
| **Radius targeting** | Google Ads location type defined by center point + distance |
| **Google Ads Editor** | Desktop tool for bulk Google Ads account changes |

---

## 15. Related Documents

| Document | Audience | Description |
|----------|----------|-------------|
| [PROCESS.md](./PROCESS.md) | All | End-to-end process overview |
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Administrators | How to deploy and configure Radium |
| [CONFIGURATION_GUIDE.md](./CONFIGURATION_GUIDE.md) | Administrators | Full parameter reference |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Developers | Technical system design |
| [CLOUD_COST.md](./CLOUD_COST.md) | Administrators | Cloud pricing and cost estimates |
| [README.md](../README.md) | All | Project overview and quick reference |

---

## 16. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-06-26 | — | Initial user manual |
