# Radium — Configuration Guide

**Project:** Radius Geo Targeting (Radium)  
**Document type:** Configuration Guide  
**Version:** 1.0  
**Last updated:** June 26, 2026  

---

## 1. Purpose

This document is the complete reference for configuring **Project Radium**. It describes every configurable parameter, where it lives in the codebase, default values, valid options, and the effect of each setting.

**Audience:** Platform administrators and developers deploying or customizing Radium.

For step-by-step deployment, see [DEPLOYMENT.md](./DEPLOYMENT.md).  
For end-user operation, see [USER_MANUAL.md](./USER_MANUAL.md).

---

## 2. Configuration Overview

Radium configuration is **file-based** — there is no external config file or environment variable system. All settings are edited in the Apps Script project source before redeployment.

```
┌─────────────────────────────────────────────────────────────────┐
│ CONFIGURATION LOCATIONS                                         │
├─────────────────────────┬───────────┬───────────────────────────┤
│ Location                │ Required? │ What it controls          │
├─────────────────────────┼───────────┼───────────────────────────┤
│ GlobalPage.html         │ Partial   │ projectParameters + API key│
│ Code.js                 │ No        │ Web app title, sandbox    │
│ Page.html               │ No        │ UI slider range, labels   │
│ FileUtils.html          │ Advanced  │ CSV format, KML parsing   │
│ Stylesheet.html         │ No        │ Visual styling            │
│ Apps Script deployment  │ Yes       │ Access, execute-as user   │
└─────────────────────────┴───────────┴───────────────────────────┘
```

### 2.1 Configuration change workflow

1. Open the Apps Script project editor.
2. Edit the relevant file(s).
3. **Save** all files.
4. **Deploy → Manage deployments → Edit → New version → Deploy**.
5. Verify changes in an incognito browser window.

> Changes are **not** visible to users until you redeploy with a new version.

---

## 3. Required Configuration

These settings must be configured before Radium is usable.

### 3.1 Maps JavaScript API key

| Property | Value |
|----------|-------|
| **File** | `GlobalPage.html` |
| **Location** | Maps `<script>` tag (bottom of file) |
| **Required** | Yes |
| **Default** | `[INSERT-API-KEY]` |

**Find this line:**

```html
<script
  src='https://maps.googleapis.com/maps/api/js?libraries=visualization,drawing,geometry&callback=initMap&key=[INSERT-API-KEY]'
  async defer></script>
```

**Replace** `[INSERT-API-KEY]` with your Google Cloud API key.

| Setting | Recommendation |
|---------|----------------|
| APIs enabled | Maps JavaScript API |
| Key restrictions | HTTP referrers + Maps JavaScript API only |
| Referrers | `https://script.google.com/*`, `https://*.googleusercontent.com/*` |

See [DEPLOYMENT.md](./DEPLOYMENT.md) Section 4 for Cloud Console setup.

---

### 3.2 Web app deployment settings

Configured in Apps Script **Deploy → New deployment**, not in source code.

| Setting | Recommended | Effect |
|---------|-------------|--------|
| **Execute as** | Me (deploying user) | Required for Spreadsheet export permissions |
| **Who has access** | Your choice | Controls who can open the web app URL |

See [DEPLOYMENT.md](./DEPLOYMENT.md) Section 8 for access options.

---

## 4. `projectParameters` Reference

The primary configuration object is defined in **`GlobalPage.html`**:

```javascript
const projectParameters = {
  mapCenter: { lat: 51.5755855, lng: 7.643094500000004 },
  customRadius: 5,
  colors: { lightGray: "#aaa", red: "#f00", green: "#0f0" },
  unwantedString: "BOMSquare",
  fileSuffix: "-calculated.csv",
  polygon: { strokeOpacity: 0.8, strokeWeight: 2, fillOpacity: 0.35 },
  circle: { strokeOpacity: 0.8, strokeWeight: 2, fillOpacity: 0.35 },
  csvConfig: {
    accountId: "[Insert-your-account-id]",
    campaignName: "[Insert-your-campaign-name]",
    radiusUnit: "km",
    intersectionTreshold: 90,
    minRadius: 3,
  },
  spreadsheetID: "[Insert-your-spreadsheet-id]",
};
```

---

### 4.1 Map settings

#### `mapCenter`

| Property | Detail |
|----------|--------|
| **Type** | `{ lat: number, lng: number }` |
| **Default** | `{ lat: 51.5755855, lng: 7.643094500000004 }` (Germany) |
| **Required** | No |
| **Used by** | `initMap()` — initial map viewport before file upload |

**When to change:** Set to coordinates near your primary market so the map shows a relevant region on first load.

**Example — Barcelona:**

```javascript
mapCenter: { lat: 41.3851, lng: 2.1734 },
```

---

#### `customRadius`

| Property | Detail |
|----------|--------|
| **Type** | `number` (kilometers) |
| **Default** | `5` |
| **Required** | No |
| **Used by** | Initial Custom Circle radius when locations are loaded |

**When to change:** If your typical service radius is consistently larger or smaller than 5 km.

**Related UI:** The slider in `Page.html` allows users to adjust custom radius from 1–20 km at runtime. This setting only affects the **initial** value.

---

### 4.2 Visual settings — `colors`

| Key | Default | Used for |
|-----|---------|----------|
| `red` | `"#f00"` | Business targeting area polygons (KML/CSV upload) |
| `green` | `"#0f0"` | Internal polygon area calculations (not prominently visible) |
| `lightGray` | `"#aaa"` | Rectangle, circles, and overlay shapes |

**Example — brand colors:**

```javascript
colors: {
  lightGray: "#cccccc",
  red: "#d32f2f",
  green: "#388e3c",
},
```

Use standard CSS hex color values.

---

#### `polygon` and `circle` styling

| Property | Default | Range | Effect |
|----------|---------|-------|--------|
| `strokeOpacity` | `0.8` | 0.0 – 1.0 | Border transparency |
| `strokeWeight` | `2` | 1+ | Border width (pixels) |
| `fillOpacity` | `0.35` | 0.0 – 1.0 | Fill transparency |

**Example — more visible overlays:**

```javascript
circle: {
  strokeOpacity: 1.0,
  strokeWeight: 3,
  fillOpacity: 0.5,
},
```

---

### 4.3 File and export settings

#### `fileSuffix`

| Property | Detail |
|----------|--------|
| **Type** | `string` |
| **Default** | `"-calculated.csv"` |
| **Used by** | `createCsvFileAndDownload()` in `FileUtils.html` |

**Output filename pattern:**

```
{original-upload-name}{fileSuffix}
```

Example: Upload `delivery-zones.kml` → download `delivery-zones-calculated.csv`

**Example — dated suffix:**

```javascript
fileSuffix: "-radium-export.csv",
```

---

#### `unwantedString`

| Property | Detail |
|----------|--------|
| **Type** | `string` |
| **Default** | `"BOMSquare"` |
| **Used by** | `removeUnwantedPlacemarks()` in `FileUtils.html` |

KML placemarks whose **name** exactly matches this string are excluded from processing. The default value removes a known artifact placemark from some My Maps exports.

**Example — exclude a reference layer:**

```javascript
unwantedString: "Reference Grid",
```

Set to a name that will never appear in your legitimate placemarks, or leave as default if not applicable.

---

### 4.4 CSV export settings — `csvConfig`

These values populate the downloaded CSV used for Google Ads Editor import.

#### `accountId`

| Property | Detail |
|----------|--------|
| **Type** | `string` |
| **Default** | `"[Insert-your-account-id]"` |
| **Required for export** | Recommended |
| **CSV column** | Account ID |

**Format:** Google Ads account ID, typically `XXX-XXX-XXXX`.

**Example:**

```javascript
accountId: "123-456-7890",
```

---

#### `campaignName`

| Property | Detail |
|----------|--------|
| **Type** | `string` |
| **Default** | `"[Insert-your-campaign-name]"` |
| **Required for export** | Recommended |
| **CSV column** | Campaign |

Must match the campaign name in Google Ads Editor for successful import.

**Example:**

```javascript
campaignName: "Local Delivery - Search",
```

---

#### `radiusUnit`

| Property | Detail |
|----------|--------|
| **Type** | `string` |
| **Default** | `"km"` |
| **Valid values** | `"km"` only (miles not supported) |
| **Used by** | CSV Location string, Radius unit column, Spreadsheet export |

**Location string format in CSV:**

```
{radius}{unit}:{latitude}:{longitude}
```

Example: `5km:41.375597:2.131111`

> **Limitation:** The code comment states km → mi conversion is not yet supported. Changing this to `"mi"` without code changes would produce incorrect values because all internal calculations use kilometers.

---

#### `intersectionTreshold`

| Property | Detail |
|----------|--------|
| **Type** | `number` (percentage) |
| **Default** | `90` |
| **Used by** | `getThresholdRadius()` in `ShapesUtils.html` |
| **Effect** | Minimum % of business area that Threshold Circle must cover |

**How it works:** The algorithm increases radius from `minRadius` in 0.1 km steps until intersection ≥ this threshold.

| Value | Effect |
|-------|--------|
| `80` | Smaller threshold circles; less coverage guarantee |
| `90` | Default balanced setting |
| `95` | Larger threshold circles; tighter coverage requirement |
| `99` | Very large circles; approaches Large Circle behavior |

**Example — tighter coverage:**

```javascript
intersectionTreshold: 95,
```

> **Note:** The parameter name uses `Treshold` (typo) in source code — keep this spelling when editing.

---

#### `minRadius`

| Property | Detail |
|----------|--------|
| **Type** | `number` (kilometers) |
| **Default** | `3` |
| **Used by** | `getThresholdRadius()` in `ShapesUtils.html` |
| **Effect** | Starting radius for threshold circle search |

**When to change:**

| Scenario | Suggested value |
|----------|-----------------|
| Urban dense delivery | `2` |
| Default / mixed | `3` |
| Rural / wide service areas | `5` or higher |

If the business area is very large and threshold never exceeds 90% within the large circle radius, increase `minRadius` or use Custom/Large circle manually.

---

### 4.5 Spreadsheet settings

#### `spreadsheetID`

| Property | Detail |
|----------|--------|
| **Type** | `string` |
| **Default** | `"[Insert-your-spreadsheet-id]"` |
| **Required** | Only for **Export to Spreadsheet** feature |
| **Used by** | `exportToSpreadsheet()` in `FileUtils.html` and `Code.js` |

**How to obtain the ID** from the Spreadsheet URL:

```
https://docs.google.com/spreadsheets/d/{SPREADSHEET_ID}/edit
```

**Template:** [Radium Spreadsheet template](https://docs.google.com/spreadsheets/d/1yLLgjJkvATAII_jJdAP4cIfqULB1dp99BPCl7zQvC9Q/edit?usp=sharing&resourcekey=0-boJqFBywVR5zYUdTUSOqvw)

**Requirements:**

- Deploying user must have **Editor** access to the spreadsheet.
- Spreadsheet must contain a sheet named **`Locations`** (provided in template).

**Example:**

```javascript
spreadsheetID: "1yLLgjJkvATAII_jJdAP4cIfqULB1dp99BPCl7zQvC9Q",
```

---

## 5. Complete Parameter Summary Table

| Parameter | File | Default | Required | Affects |
|-----------|------|---------|----------|---------|
| Maps API key | `GlobalPage.html` | Placeholder | **Yes** | Map rendering |
| `mapCenter` | `GlobalPage.html` | Germany coords | No | Initial map view |
| `customRadius` | `GlobalPage.html` | `5` | No | Initial custom circle |
| `colors.*` | `GlobalPage.html` | Red/gray/green | No | Map overlay colors |
| `polygon.*` | `GlobalPage.html` | See above | No | Polygon styling |
| `circle.*` | `GlobalPage.html` | See above | No | Circle styling |
| `fileSuffix` | `GlobalPage.html` | `-calculated.csv` | No | Download filename |
| `unwantedString` | `GlobalPage.html` | `BOMSquare` | No | KML placemark filter |
| `csvConfig.accountId` | `GlobalPage.html` | Placeholder | Recommended | CSV export |
| `csvConfig.campaignName` | `GlobalPage.html` | Placeholder | Recommended | CSV export |
| `csvConfig.radiusUnit` | `GlobalPage.html` | `km` | No | CSV/Sheet format |
| `csvConfig.intersectionTreshold` | `GlobalPage.html` | `90` | No | Threshold circle algorithm |
| `csvConfig.minRadius` | `GlobalPage.html` | `3` | No | Threshold circle algorithm |
| `spreadsheetID` | `GlobalPage.html` | Placeholder | Optional | Sheet export |
| Web app title | `Code.js` | `Project Radium` | No | Browser tab title |
| Custom slider range | `Page.html` | 1–20 km | No | UI slider limits |
| CSV header/columns | `FileUtils.html` | Fixed | Advanced | Export format |

---

## 6. Server-Side Configuration (`Code.js`)

### 6.1 Web app title

```javascript
function doGet() {
  const htmlTemplate = HtmlService.createTemplateFromFile('Page');
  return htmlTemplate.evaluate()
      .setTitle('Project Radium')
      .setSandboxMode(HtmlService.SandboxMode.IFRAME);
}
```

| Setting | Default | Customization |
|---------|---------|---------------|
| `setTitle()` | `'Project Radium'` | Change browser tab title |
| `SandboxMode` | `IFRAME` | Do not change unless you understand HtmlService security implications |
| Template file | `'Page'` | Must match `Page.html` filename |

**Example — white-label title:**

```javascript
.setTitle('Acme Geo Targeting Tool')
```

---

### 6.2 Spreadsheet sheet name

Hardcoded in `Code.js`:

```javascript
const sheet = ss.getSheetByName("Locations");
```

To use a different sheet tab name, change `"Locations"` in `exportToSpreadsheet()` and ensure your spreadsheet matches.

---

## 7. UI Configuration (`Page.html`)

### 7.1 Custom radius slider

```html
<input id="sliderRadius"
       type="range"
       min="1"
       max="20"
       value="5"
       step="0.1" />
```

| Attribute | Default | Effect |
|-----------|---------|--------|
| `min` | `1` | Minimum slider radius (km) |
| `max` | `20` | Maximum slider radius (km) |
| `value` | `5` | Initial slider position (should match `customRadius`) |
| `step` | `0.1` | Increment per slider movement |

**Example — allow up to 50 km radius:**

```html
min="1" max="50" value="5" step="0.5"
```

Also update `projectParameters.customRadius` if you change the default `value`.

---

### 7.2 Page header title

In `Page.html`:

```html
<span class="mdl-layout-title">Project Radium</span>
<title>Project Radium</title>
```

Change both for consistent branding in the header and browser tab (along with `Code.js` `setTitle`).

---

### 7.3 Map zoom level

Hardcoded in `GlobalPage.html` → `initMap()`:

```javascript
globalMap = new google.maps.Map(document.getElementById('map'), {
  zoom: 10,
  center: projectParameters.mapCenter,
  mapTypeId: google.maps.MapTypeId.TERRAIN,
});
```

| Setting | Default | Options |
|---------|---------|---------|
| `zoom` | `10` | `1` (world) to `21` (street) |
| `mapTypeId` | `TERRAIN` | `ROADMAP`, `SATELLITE`, `HYBRID`, `TERRAIN` |

---

## 8. Advanced Customization

These changes require editing logic beyond `projectParameters` and should be tested thoroughly.

### 8.1 CSV output format

**File:** `FileUtils.html`

**Header** (function `getCsvHeader()`):

```javascript
return "Account ID, Campaign, Location, Radius, Unit";
```

**Row construction** (function `createCsvContent()`):

```javascript
csvLine.push(projectParameters.csvConfig.accountId);
csvLine.push(projectParameters.csvConfig.campaignName);
csvLine.push(`${selectedCircle.radius}${projectParameters.csvConfig.radiusUnit}:${selectedCircle.center.lat}:${selectedCircle.center.lng}`);
csvLine.push(locationData[locationData.selected].radius);
csvLine.push(projectParameters.csvConfig.radiusUnit);
```

To support a different ad platform or Ads Editor format, modify these functions. Keep column order aligned with your import tool requirements.

---

### 8.2 KML area naming (3-character codes)

**File:** `FileUtils.html` → `mapPolygonsToNameAndCoordinates()`

```javascript
const resultMap = new Map(placemarks.map(placemark =>
  [placemark.name.Text.substring(0, 3), []]));
```

Area codes in the dropdown are the **first 3 characters** of each KML placemark name.

**To use full names:**

```javascript
[placemark.name.Text, []]
// and update the .get() call accordingly
```

**To use a fixed prefix length of 5:**

```javascript
[placemark.name.Text.substring(0, 5), []]
```

---

### 8.3 CSV input delimiter

**File:** `FileUtils.html` → `mapCenterRadiusToNameAndCoordinates()`

CSV input expects semicolon delimiter via PapaParse default parsing of rows. The sample format is:

```
latitude;longitude;radius;location_name
```

Changing delimiter requires adjusting how `Papa.parse` is called or pre-processing the file content.

---

### 8.4 Default selected circle type

**File:** `FileUtils.html` → `populateLocationsMap()`

```javascript
let location = {
  // ...
  'selected': 'thresholdCircle',
};
```

| Value | Circle type |
|-------|-------------|
| `'thresholdCircle'` | Threshold (default) |
| `'largeCircle'` | Large |
| `'smallCircle'` | Small |
| `'customCircle'` | Custom |

---

### 8.5 Visual styling

**File:** `Stylesheet.html`

Customize layout, map size, control panel width, table styling, and colors not covered by `projectParameters.colors`.

Key classes: `.map`, `.controls`, `.wrapper`, `.targeting-info`, `.section`

---

## 9. Configuration Recipes

### 9.1 Minimal production setup

Only required and recommended settings:

```javascript
// GlobalPage.html — projectParameters excerpt
csvConfig: {
  accountId: "123-456-7890",
  campaignName: "Local Campaign",
  radiusUnit: "km",
  intersectionTreshold: 90,
  minRadius: 3,
},
mapCenter: { lat: 40.4168, lng: -3.7038 },  // Madrid
```

Plus Maps API key in the script tag. Redeploy.

---

### 9.2 Agency setup with Spreadsheet storage

```javascript
csvConfig: {
  accountId: "[Set per client at export time or use placeholder]",
  campaignName: "[Set per client]",
  radiusUnit: "km",
  intersectionTreshold: 90,
  minRadius: 3,
},
spreadsheetID: "your-copy-of-template-spreadsheet-id",
mapCenter: { lat: 51.5074, lng: -0.1278 },  // London
```

Deploy with **Execute as: Me** and **Who has access: Anyone within domain**.

---

### 9.3 Rural delivery — wider radius defaults

```javascript
customRadius: 15,
csvConfig: {
  accountId: "123-456-7890",
  campaignName: "Rural Delivery",
  radiusUnit: "km",
  intersectionTreshold: 85,
  minRadius: 5,
},
```

Also update `Page.html` slider: `max="50"`.

---

### 9.4 Tight urban targeting

```javascript
customRadius: 3,
csvConfig: {
  accountId: "123-456-7890",
  campaignName: "Urban Core",
  radiusUnit: "km",
  intersectionTreshold: 95,
  minRadius: 1,
},
```

---

## 10. Configuration Validation Checklist

Before sharing the web app URL with users:

| # | Check | Pass |
|---|-------|------|
| 1 | Maps API key replaced (not `[INSERT-API-KEY]`) | ☐ |
| 2 | Map loads on web app URL | ☐ |
| 3 | `accountId` set to real Google Ads account ID | ☐ |
| 4 | `campaignName` matches target campaign | ☐ |
| 5 | `mapCenter` set near your market | ☐ |
| 6 | Sample KML upload works | ☐ |
| 7 | Sample CSV upload works | ☐ |
| 8 | Downloaded CSV has correct account/campaign | ☐ |
| 9 | (If used) `spreadsheetID` set and export succeeds | ☐ |
| 10 | New deployment version published after changes | ☐ |

---

## 11. Configuration vs. Runtime Behavior

Some values are configured at deploy time; others are set by users at runtime.

| Setting | Configured by admin | Changed by user in UI |
|---------|--------------------|-----------------------|
| Maps API key | Yes | No |
| `mapCenter` | Yes | No (map recenters on upload) |
| `intersectionTreshold` | Yes | No |
| `accountId` / `campaignName` | Yes | No |
| Selected circle type | Default only | Yes (per area) |
| Custom radius | Initial value only | Yes (slider + drag) |
| Display shape checkboxes | N/A | Yes |
| Export filename suffix | Yes | No (derived from upload name) |

---

## 12. Troubleshooting Configuration

| Issue | Configuration cause | Fix |
|-------|---------------------|-----|
| Map blank | Invalid API key | Update key in `GlobalPage.html` |
| CSV shows placeholders | Default `accountId` / `campaignName` | Set real values in `csvConfig` |
| Threshold circle too small | `minRadius` too low for area size | Increase `minRadius` |
| Threshold circle too large | `intersectionTreshold` too high | Lower toward `85`–`90` |
| Spreadsheet export fails | Invalid `spreadsheetID` | Copy ID from spreadsheet URL |
| Wrong area names in dropdown | 3-char KML naming | Rename placemarks or customize `FileUtils.html` |
| Changes not visible | Old deployment active | Redeploy with new version |
| Miles not working | `radiusUnit: "mi"` without code changes | Keep `"km"` until conversion is implemented |

---

## 13. Related Documents

| Document | Description |
|----------|-------------|
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Deploy and authorize the web app |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | How configuration flows through components |
| [USER_MANUAL.md](./USER_MANUAL.md) | End-user guide (runtime UI, not admin config) |
| [CLOUD_COST.md](./CLOUD_COST.md) | Maps API billing impact of deployment |
| [PROCESS.md](./PROCESS.md) | Operational workflow |
| [README.md](../README.md) | Project overview |

---

## 14. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-06-26 | — | Initial configuration guide |
