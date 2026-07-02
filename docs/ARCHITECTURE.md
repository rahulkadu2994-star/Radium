# Radium — Architecture Document

**Project:** Radius Geo Targeting (Radium)  
**Document type:** Architecture Document  
**Version:** 1.0  
**Last updated:** June 26, 2026  

---

## 1. Purpose

This document describes the technical architecture of **Project Radium** — a Google Apps Script web application that converts business delivery areas (polygons or point/radius pairs) into optimized Google Ads radius targeting settings.

It is intended for developers, platform administrators, and technical stakeholders who need to understand system structure, component interactions, data flow, integrations, and extension points.

For operational workflows, see [PROCESS.md](./PROCESS.md).

---

## 2. Architecture Overview

Radium follows a **thin-server, rich-client** architecture deployed entirely within the Google Apps Script ecosystem. The server exposes a single HTML web app entry point and two server-side RPC functions. All geospatial computation, UI interaction, and file generation run in the user's browser.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           EXTERNAL SYSTEMS                                  │
├─────────────────┬─────────────────┬─────────────────┬───────────────────────┤
│ Google My Maps  │ Google Maps     │ Google Sheets   │ Google Ads / Editor   │
│ (KML source)    │ JavaScript API  │ (optional store)│ (target platform)     │
└────────┬────────┴────────┬────────┴────────┬────────┴───────────┬───────────┘
         │                 │                 │                    │
         │ KML/CSV         │ Map render      │ Spreadsheet write  │ CSV import
         ▼                 ▼                 ▼                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     RADium WEB APPLICATION                                  │
│                  (Google Apps Script Web App)                               │
├─────────────────────────────────────────────────────────────────────────────┤
│  CLIENT (Browser)                    │  SERVER (Apps Script)                │
│  ─────────────────                   │  ────────────────────                │
│  Page.html          UI shell         │  Code.js                             │
│  GlobalPage.html    Config & state   │    doGet()          Serve web app    │
│  ShapesUtils.html   Geometry engine  │    parseXml()       KML → JSON       │
│  FileUtils.html     I/O & export     │    exportToSpreadsheet()             │
│  HtmlUtils.html     UI logic         │                                      │
│  Stylesheet.html    Presentation     │                                      │
└─────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     CLIENT-SIDE LIBRARIES (CDN)                             │
│  JSTS · d3-polygon · PapaParse · Material Design Lite · Google Maps API     │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.1 Architectural style

| Characteristic | Description |
|----------------|-------------|
| **Pattern** | Single-page application (SPA) embedded in Apps Script HtmlService |
| **Compute model** | Client-side geospatial processing; server-side XML parsing and Sheets I/O only |
| **State** | In-memory browser globals; no server-side session or database |
| **Deployment unit** | One Apps Script project deployed as a Web App |
| **Multi-tenancy** | Stateless per session; same deployment serves multiple users/clients |

### 2.2 Design principles

1. **Privacy by default** — Uploaded map files are never persisted on the server.
2. **Minimal server surface** — Only `doGet`, `parseXml`, and `exportToSpreadsheet` run server-side.
3. **Visual decision support** — Interactive map and metrics help users choose radius settings.
4. **Export-oriented output** — Results are formatted for Google Ads Editor import.
5. **Configurable defaults** — Threshold, radius, and export metadata are centralized in `projectParameters`.

---

## 3. System Context

### 3.1 Context diagram

```
                    ┌──────────────────┐
                    │  Campaign Manager │
                    │  (End User)       │
                    └────────┬─────────┘
                             │
              Upload KML/CSV │ Download CSV / Export
                             ▼
                    ┌──────────────────┐
                    │   Radium Web App  │
                    │  (Apps Script)    │
                    └────────┬─────────┘
           ┌─────────────────┼─────────────────┐
           │                 │                 │
           ▼                 ▼                 ▼
   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
   │ Maps JS API  │  │ Google Sheets│  │ Google Ads   │
   │ (rendering,  │  │ (optional    │  │ Editor / UI  │
   │  geometry)   │  │  persistence)│  │ (consumption)│
   └──────────────┘  └──────────────┘  └──────────────┘
```

### 3.2 Boundaries

| Boundary | Inside Radium | Outside Radium |
|----------|---------------|----------------|
| Map file creation | — | Google My Maps, GIS tools, spreadsheets |
| Geo computation | Circle/polygon metrics, intersection, union | — |
| Targeting application | CSV/Sheet generation | Google Ads Editor, Ads UI |
| Authentication | Apps Script Web App access control | Google account IAM |
| API billing | — | Google Cloud (Maps API key) |

---

## 4. Deployment Architecture

### 4.1 Runtime environment

```
┌─────────────────────────────────────────────────────────┐
│ Google Apps Script Project                              │
│                                                         │
│  Code.gs (from Code.js)                                 │
│    ├── doGet()                                          │
│    ├── parseXml()                                       │
│    ├── elementToJSON()                                  │
│    ├── listToMap() / mapToList()                        │
│    ├── updateSheetValues()                              │
│    └── exportToSpreadsheet()                            │
│                                                         │
│  HTML Files (included via HtmlService)                  │
│    ├── Page.html                                        │
│    ├── GlobalPage.html                                  │
│    ├── FileUtils.html                                   │
│    ├── HtmlUtils.html                                   │
│    ├── ShapesUtils.html                                 │
│    └── Stylesheet.html                                  │
│                                                         │
│  Deployment: Web App                                    │
│    Execute as: Deploying user                           │
│    Access: Configurable (Anyone / Domain / User)        │
└─────────────────────────────────────────────────────────┘
```

### 4.2 HtmlService composition

`Page.html` is the root template. Server-side includes assemble the full application:

```html
<?!= HtmlService.createHtmlOutputFromFile('Stylesheet').getContent(); ?>
<!-- ... body content ... -->
<?!= HtmlService.createHtmlOutputFromFile('FileUtils').getContent(); ?>
<?!= HtmlService.createHtmlOutputFromFile('ShapesUtils').getContent(); ?>
<?!= HtmlService.createHtmlOutputFromFile('HtmlUtils').getContent(); ?>
<?!= HtmlService.createHtmlOutputFromFile('GlobalPage').getContent(); ?>
```

Scripts load in dependency order: utilities first, configuration and map initialization last.

### 4.3 Sandbox mode

`doGet()` sets `HtmlService.SandboxMode.IFRAME`, running the client app inside a sandboxed iframe with access to `google.script.run` for server RPC calls.

---

## 5. Application Layers

```
┌─────────────────────────────────────────────────────────────┐
│ PRESENTATION LAYER                                          │
│  Page.html · Stylesheet.html · Material Design Lite         │
│  Map container · Dialogs · Controls · Metrics table         │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ APPLICATION / UI LOGIC LAYER                                │
│  HtmlUtils.html · GlobalPage.html                           │
│  Area selection · Checkbox/radio state · Inner HTML updates │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ DOMAIN / GEOMETRY LAYER                                     │
│  ShapesUtils.html                                           │
│  Polygon union · Circle fit · Intersection · Metrics        │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ I/O LAYER                                                   │
│  FileUtils.html · Code.js                                   │
│  KML/CSV ingest · CSV download · Spreadsheet export         │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Component Architecture

### 6.1 Component map

| Component | File | Responsibility |
|-----------|------|----------------|
| **Web Entry** | `Code.js` → `doGet()` | Serves evaluated `Page.html` template |
| **XML Parser** | `Code.js` → `parseXml()` | Converts KML XML to JSON via `XmlService` |
| **Sheet Exporter** | `Code.js` → `exportToSpreadsheet()` | Merges targeting data into Google Sheets |
| **UI Shell** | `Page.html` | Layout, header, map pane, control panel, dialogs |
| **Configuration** | `GlobalPage.html` | `projectParameters`, global state, Maps API init |
| **Geometry Engine** | `ShapesUtils.html` | Polygon/circle math, JSTS operations, map overlays |
| **File Handler** | `FileUtils.html` | Upload handlers, CSV generation, spreadsheet RPC |
| **UI Controller** | `HtmlUtils.html` | Checkbox/radio/slider logic, metrics display |
| **Styling** | `Stylesheet.html` | CSS for layout, map, controls, tables |

### 6.2 Server-side components (`Code.js`)

#### `doGet()`

- Creates HTML template from `Page.html`
- Evaluates and returns web app response
- Sets title: `Project Radium`
- Sets sandbox mode: `IFRAME`

#### `parseXml(xmlText)`

- Pre-processes XML: replaces `0.0` coordinates with `0` (KML compatibility fix)
- Parses via `XmlService.parse()`
- Recursively converts XML DOM to JSON via `elementToJSON()`
- Called from client via `google.script.run.withSuccessHandler(parseContentJsonObject).parseXml(xml)`

#### `exportToSpreadsheet(spreadsheetID, locationsMap, radiusUnit)`

- Opens spreadsheet by ID via `SpreadsheetApp.openById()`
- Reads existing **Locations** sheet rows (row 2 onward)
- Merges new targeting settings via `updateSheetValues()` (preserves unmodified locations)
- Writes updated rows back to sheet

#### Helper functions

| Function | Purpose |
|----------|---------|
| `listToMap(values)` | Converts sheet rows to location map keyed by name |
| `mapToList(valuesMap)` | Converts location map back to sheet rows |
| `updateSheetValues(sheetValues, locationsMap, radiusUnit)` | Merges selected circle data into sheet format |

### 6.3 Client-side components

#### `GlobalPage.html` — Configuration and global state

Central configuration object:

```javascript
const projectParameters = {
  mapCenter: { lat, lng },
  customRadius: 5,
  colors: { lightGray, red, green },
  unwantedString: "BOMSquare",
  fileSuffix: "-calculated.csv",
  polygon: { strokeOpacity, strokeWeight, fillOpacity },
  circle: { strokeOpacity, strokeWeight, fillOpacity },
  csvConfig: {
    accountId, campaignName, radiusUnit, intersectionTreshold, minRadius
  },
  spreadsheetID: "[Insert-your-spreadsheet-id]"
};
```

Global runtime state:

| Variable | Type | Purpose |
|----------|------|---------|
| `globalMap` | `google.maps.Map` | Map instance |
| `globalPolygonsMap` | `Map<string, Polygon[]>` | Area code → polygon overlays |
| `globalLocationsMap` | `Object` | Area code → circle metrics and selection |
| `globalCodeName` | `string` | Currently selected area |
| `globalUnionPolygonArea` | `google.maps.Polygon` | Active area polygon on map |
| `globalSquareCoords` | `Object[]` | Bounding rectangle coordinates |
| `globalBusinessSize` | `number` | Active area size (km²) |
| `global*Circle` | `google.maps.Circle` | Overlay references for each circle type |
| `filename` | `string` | Original uploaded filename |

#### `ShapesUtils.html` — Geometry engine

| Function group | Key functions | Description |
|----------------|---------------|-------------|
| **Polygon** | `unionOfPolygons`, `getIntersection`, `getPolygonSize`, `drawPolygon` | JSTS-based union and intersection; d3 area calculation |
| **Circle** | `getCircle`, `getThresholdRadius`, `convertCircleToPolygon`, `drawCircle` | Radius fitting and metric computation |
| **Bounds** | `getSquareCoords`, `getCenter`, `getLargeRadius`, `getSmallRadius` | Bounding rectangle and inscribed/circumscribed circles |
| **Coordinates** | `parseCoordsToLatLng`, `convertToPoints` | KML coordinate string parsing |

#### `FileUtils.html` — Input/output

| Function | Trigger | Description |
|----------|---------|-------------|
| `parseContentJsonObject` | KML upload success | Maps JSON to polygons, populates locations, renders UI |
| `parseCsvContent` | CSV upload | PapaParse → polygon map from lat/lng/radius |
| `mapPolygonsToNameAndCoordinates` | KML parse | Extracts placemarks; keys areas by first 3 chars of name |
| `mapCenterRadiusToNameAndCoordinates` | CSV parse | Builds circle polygons from CSV rows |
| `populateLocationsMap` | After ingest | Computes all circle types and metrics per area |
| `downloadRecommendations` | Button click | Triggers local CSV download |
| `exportToSpreadsheet` | Button click | RPC to server `exportToSpreadsheet()` |

#### `HtmlUtils.html` — UI controller

| Function | Description |
|----------|-------------|
| `updatedSelectedOptions` | Switches active area; recalculates UI |
| `updateCheckboxes` / `update*CircleCheckboxAndRedrawShape` | Toggles map overlays |
| `updateSelectedCircle` | Persists radio selection to `globalLocationsMap` |
| `calculateCustomFields` | Updates custom circle on slider change |
| `updateInnerHTML` / `updateCircleInnerHtml` | Refreshes metrics table |
| `toggleAdditionalInfo` | Shows/hides extended metrics rows |

---

## 7. Data Architecture

### 7.1 Input data models

#### KML structure (expected)

```
kml
└── Document
    └── Placemark[] (or Folder.Placemark[])
        ├── name.Text          → area identifier (first 3 chars = code)
        └── Polygon
            └── outerBoundaryIs
                └── LinearRing
                    └── coordinates.Text  → "lng,lat,0 lng,lat,0 ..."
```

#### CSV structure

```
latitude;longitude;radius;location_name
```

Example: `41.3755972;2.1311113;4km;Barcelona`

### 7.2 Internal data model — `globalLocationsMap`

Each area key maps to:

```javascript
{
  center: { lat, lng },
  largeCircle: CircleMetrics,
  smallCircle: CircleMetrics,
  thresholdCircle: CircleMetrics,
  customCircle: CircleMetrics,
  selected: "thresholdCircle" | "largeCircle" | "smallCircle" | "customCircle"
}
```

#### `CircleMetrics` object

```javascript
{
  center: { lat, lng },
  radius: number,              // km, 1 decimal
  size: number,                  // circle area km²
  intersectionPercent: number,   // % of business area covered
  intersectionSize: number,      // km²
  wastePercent: number,          // % waste relative to business area
  wasteSize: number,             // km²
  score: number                  // intersectionPercent - wastePercent
}
```

### 7.3 Output data models

#### Downloaded CSV

| Column | Source | Example |
|--------|--------|---------|
| Account ID | `projectParameters.csvConfig.accountId` | `123-456-7890` |
| Campaign | `projectParameters.csvConfig.campaignName` | `Local Campaign` |
| Location | Selected circle | `5km:41.375597:2.131111` |
| Radius | Selected circle radius | `5` |
| Unit | `projectParameters.csvConfig.radiusUnit` | `km` |

#### Spreadsheet **Locations** tab

| Column | Content |
|--------|---------|
| Location name | Area key |
| Radius | Selected radius (km) |
| Latitude | Center lat |
| Longitude | Center lng |
| Location string | `(5km:41.375597:2.131111)` |

---

## 8. Sequence Diagrams

### 8.1 Application initialization

```
Browser                    Apps Script              Maps API
   │                           │                      │
   │──── GET (Web App URL) ───▶│                      │
   │◀─── Page.html (evaluated) │                      │
   │                           │                      │
   │── Load CDN libs ─────────────────────────────────▶│
   │── initMap() ──────────────────────────────────────▶│
   │◀── Map rendered ──────────────────────────────────│
```

### 8.2 KML upload flow

```
User          FileUtils         Code.js (server)    ShapesUtils       HtmlUtils
 │                │                   │                  │                │
 │─ Select KML ──▶│                   │                  │                │
 │─ Upload ──────▶│                   │                  │                │
 │                │── FileReader ──▶  │                  │                │
 │                │── parseXml() ────▶│                  │                │
 │                │◀── JSON ──────────│                  │                │
 │                │── parseContentJsonObject() ─────────▶│                │
 │                │                   │                  │── union/draw ─▶│
 │                │                   │                  │── getCircle() ─▶│
 │                │── populateLocationsMap() ───────────▶│                │
 │                │── updateUI() ─────────────────────────────────────────▶│
 │◀── Map + controls enabled ───────────────────────────────────────────────│
```

### 8.3 CSV upload flow

```
User          FileUtils         PapaParse         ShapesUtils       HtmlUtils
 │                │                 │                  │                │
 │─ Select CSV ──▶│                 │                  │                │
 │─ Upload ──────▶│                 │                  │                │
 │                │── parse() ─────▶│                  │                │
 │                │── mapCenterRadiusToNameAndCoordinates() ────────────▶│
 │                │── populateLocationsMap() ──────────▶│                │
 │                │── drawAllPolygons() ───────────────▶│                │
 │                │── updateUI() ───────────────────────────────────────▶│
```

Note: CSV parsing is fully client-side; no server RPC is invoked.

### 8.4 Spreadsheet export flow

```
User          FileUtils         Code.js (server)       Google Sheets
 │                │                   │                      │
 │─ Export ──────▶│                   │                      │
 │                │── exportToSpreadsheet(id, map, unit) ──▶│
 │                │                   │── openById() ───────▶│
 │                │                   │── read Locations ───▶│
 │                │                   │── merge values ──────│
 │                │                   │── write Locations ──▶│
 │                │◀── success ───────│                      │
 │◀── Link to sheet│                  │                      │
```

### 8.5 Local CSV download flow

```
User          FileUtils
 │                │
 │─ Download ────▶│
 │                │── createCsvContent(globalLocationsMap)
 │                │── Blob + anchor click
 │◀── {filename}-calculated.csv
```

Fully client-side; no server involvement.

---

## 9. Geospatial Algorithm Architecture

### 9.1 Processing pipeline per area

```
Input Polygon(s)
      │
      ▼
┌─────────────┐
│ Union       │  JSTS unionOfPolygons()
│ (if multi)  │
└──────┬──────┘
       ▼
┌─────────────┐
│ Bounding    │  getSquareCoords() — min/max lat/lng
│ Rectangle   │
└──────┬──────┘
       ▼
┌─────────────────────────────────────────────────────┐
│ Parallel circle computation                           │
│  Large:    radius = center → corner distance        │
│  Small:    radius = center → edge distance          │
│  Threshold: iterative from minRadius until ≥ 90%    │
│  Custom:   user-defined radius (default 5 km)       │
└──────┬──────────────────────────────────────────────┘
       ▼
┌─────────────┐
│ Metrics     │  intersection %, waste %, score
│ per circle  │
└─────────────┘
```

### 9.2 Threshold radius algorithm

`getThresholdRadius()` iterates from `minRadius` (default 3 km) in 0.1 km steps up to the large circle radius. At each step it:

1. Converts the trial circle to a 720-point polygon
2. Computes intersection area with the business polygon (JSTS + d3)
3. Calculates intersection as a percentage of total business area
4. Stops when percentage exceeds `intersectionTreshold` (default 90%)

### 9.3 Area and intersection calculation

Circles are approximated as polygons (720 vertices) for intersection operations. Area is computed using `d3.polygonArea()` on coordinate arrays transformed via `convertToPoints()` (lat/lng offset by +90/+180 for planar approximation).

Intersection size uses JSTS `intersection()` between two polygon geometries.

---

## 10. Integration Architecture

### 10.1 Google Maps JavaScript API

| Library | Usage |
|---------|-------|
| `maps` | Map rendering, Polygon, Circle overlays |
| `geometry` | `computeDistanceBetween`, `computeOffset` for radius math |
| `visualization` | Loaded but not actively used in current code |
| `drawing` | Loaded but not actively used in current code |

**Authentication:** API key embedded in `GlobalPage.html` script tag.  
**Billing:** Charged to the Google Cloud project owning the key.

### 10.2 Google Apps Script RPC

Client calls server via `google.script.run`:

```javascript
let googleScriptRun = google.script.run
  .withFailureHandler((error) => alert(`Error occured: ${error.message}`));
```

| RPC call | Direction | Payload |
|----------|-----------|---------|
| `parseXml(xml)` | Client → Server | Raw KML XML string |
| `exportToSpreadsheet(id, map, unit)` | Client → Server | Spreadsheet ID, locations map, unit |

### 10.3 Google Sheets API (via SpreadsheetApp)

- **Read:** Existing **Locations** tab rows
- **Write:** Merged location rows (upsert by location name)
- **Merge semantics:** Locations not present in current upload are preserved

### 10.4 Google Ads consumption

Radium does not integrate directly with the Google Ads API. Output is consumed externally:

| Path | Format | Consumer |
|------|--------|----------|
| Direct CSV download | `{name}-calculated.csv` | Google Ads Editor import |
| Spreadsheet export | **Locations** + **Targeting Settings** tabs | Manual export → Ads Editor |
| Manual | On-screen lat/lng/radius | Google Ads UI |

---

## 11. Technology Stack

| Layer | Technology | Version / Source |
|-------|------------|------------------|
| Runtime (server) | Google Apps Script | Managed by Google |
| Runtime (client) | Browser JavaScript (ES6) | — |
| UI framework | Material Design Lite | 1.1.3 / 1.3.0 |
| Maps | Google Maps JavaScript API | CDN, key-required |
| Geometry | JSTS | 2.2.2 (cdnjs) |
| Area math | d3-polygon | 1.0.3 (cdnjs) |
| CSV parsing | PapaParse | 4.1.1 (cdnjs) |
| Fonts | Google Fonts (Roboto) | CDN |
| Server XML | Apps Script XmlService | Built-in |
| Persistence | SpreadsheetApp | Built-in (optional) |

---

## 12. Security Architecture

### 12.1 Authentication and authorization

| Layer | Mechanism |
|-------|-----------|
| Web App access | Configured at deployment (Anyone with link / Google account / domain) |
| Apps Script execution | Runs as deploying user (`Execute as: Me`) |
| Spreadsheet access | Deploying user must have edit access to target spreadsheet |
| Maps API | API key restricted via Google Cloud Console (recommended: HTTP referrer restrictions) |

### 12.2 Data handling

| Data type | Storage | Lifetime |
|-----------|---------|----------|
| Uploaded KML/CSV | Browser memory only | Session |
| Computed metrics | Browser globals | Session |
| Downloaded CSV | User local filesystem | Permanent (user-controlled) |
| Spreadsheet data | Google Sheets | Persistent |

### 12.3 Security considerations

- **API key exposure:** Maps API key is visible in client-side HTML. Restrict by HTTP referrer in Google Cloud Console.
- **No input sanitization on server:** KML is parsed server-side; malformed XML could cause parse errors (handled by failure handler).
- **No rate limiting:** Single-user tool; no built-in throttling on RPC calls.
- **Third-party CDN dependencies:** JSTS, PapaParse, MDL loaded from external CDNs (availability and integrity risk).

---

## 13. Non-Functional Characteristics

### 13.1 Performance

| Factor | Impact |
|--------|--------|
| Client-side geometry | CPU-intensive for large/complex polygons; runs in main thread |
| Threshold iteration | O(n) loop in 0.1 km steps up to large radius |
| Circle approximation | 720 vertices per circle for intersection tests |
| KML server round-trip | One RPC per KML upload for XML parsing |
| File size limit | 30 MB (UI-stated limit) |

### 13.2 Scalability

- **Horizontal:** Each user session is independent; no shared state
- **Vertical:** Limited by browser performance and Apps Script quotas
- **Concurrent users:** Supported via Web App deployment; no session affinity required

### 13.3 Reliability

- No offline support
- No retry logic on RPC failures (alert-only via `withFailureHandler`)
- CDN library load failures would break geometry or UI

### 13.4 Known limitations

| Limitation | Detail |
|------------|--------|
| Radius unit | km only; mi conversion not implemented |
| Area naming | KML areas keyed by first 3 characters of placemark name |
| Name collisions | "Barcelona" and "Bar Harbor" would share code `Bar` |
| Planar area approximation | d3.polygonArea on projected coords; acceptable for small regions |
| No Google Ads API | Manual or Editor-based upload only |
| `initMap` callback | Registers `googleScriptRun.withSuccessHandler(initMap)` recursively (legacy pattern) |

---

## 14. Extension Points

Developers can extend Radium at these integration points:

| Extension | Location | Approach |
|-----------|----------|----------|
| Default parameters | `GlobalPage.html` → `projectParameters` | Adjust thresholds, colors, export metadata |
| CSV output format | `FileUtils.html` → `createCsvContent()` | Modify columns for other ad platforms |
| New circle type | `ShapesUtils.html` + `HtmlUtils.html` + `Page.html` | Add computation, UI checkbox, and radio option |
| Automated processing | `Code.js` + Time-driven trigger | Scan Drive folder, process files, write to BigQuery (described in README) |
| Additional input formats | `FileUtils.html` | New parser → `globalPolygonsMap` |
| Custom area naming | `FileUtils.html` → `mapPolygonsToNameAndCoordinates()` | Change key extraction logic |
| Direct Ads API upload | New server function | Requires Google Ads API OAuth and campaign mapping |

---

## 15. Repository Structure

```
radium/
├── Code.js                 # Server-side Apps Script (deploy as Code.gs)
├── Page.html               # Main UI template
├── GlobalPage.html         # Configuration and global state
├── ShapesUtils.html        # Geospatial computation engine
├── FileUtils.html          # File upload, export, ingest mappers
├── HtmlUtils.html          # UI event handlers and display updates
├── Stylesheet.html         # CSS
├── README.md               # User and deployment guide
├── CONTRIBUTING.md         # Contribution guidelines
├── LICENSE                 # Apache 2.0
├── docs/
│   ├── PROCESS.md          # Process document
│   └── ARCHITECTURE.md     # This document
├── samples/
│   ├── sample_map.kml      # KML input example
│   └── sample_csv.csv      # CSV input example
└── media/
    ├── images/             # Screenshots and diagrams
    └── videos/             # Demo and implementation guides
```

---

## 16. Related Documents

| Document | Description |
|----------|-------------|
| [PROCESS.md](./PROCESS.md) | End-to-end operational process |
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Deployment, configuration, and verification |
| [CLOUD_COST.md](./CLOUD_COST.md) | Cloud services, pricing, and cost optimization |
| [README.md](../README.md) | User guide, deployment instructions, feature overview |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | Contribution and CLA requirements |
| [USER_MANUAL.md](./USER_MANUAL.md) | End-user guide for operators |
| [CONFIGURATION_GUIDE.md](./CONFIGURATION_GUIDE.md) | Parameter reference and customization |

---

## 17. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-06-26 | — | Initial architecture document |
