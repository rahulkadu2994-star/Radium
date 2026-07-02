# Radium — Deployment Document

**Project:** Radius Geo Targeting (Radium)  
**Document type:** Deployment Document  
**Version:** 1.0  
**Last updated:** June 26, 2026  

---

## 1. Purpose

This document provides step-by-step instructions for deploying **Project Radium** as a Google Apps Script web application. It covers prerequisites, Google Cloud setup, project configuration, deployment options, verification, updates, and troubleshooting.

**Audience:** Platform administrators, developers, and agency operators responsible for hosting Radium.

**Related documents:**

- [PROCESS.md](./PROCESS.md) — Operational workflow after deployment  
- [ARCHITECTURE.md](./ARCHITECTURE.md) — Technical architecture and component details  
- [README.md](../README.md) — Feature overview and user guide  

**Video reference:** [Implementation Guide (YouTube)](https://www.youtube.com/watch?v=TdX9EifPln0)

---

## 2. Deployment Summary

| Item | Value |
|------|-------|
| **Platform** | Google Apps Script (Web App) |
| **Deployment type** | Serverless, single-project |
| **Estimated time** | 30–60 minutes (first deployment) |
| **Required accounts** | Google account, Google Cloud project (for Maps API) |
| **Required code changes** | Maps JavaScript API key (minimum) |
| **Optional setup** | Google Spreadsheet template for persistent export |

---

## 3. Prerequisites

### 3.1 Accounts and access

| Requirement | Description |
|-------------|-------------|
| Google account | Used to create and deploy the Apps Script project |
| Google Cloud project | Required to create and bill a Maps JavaScript API key |
| (Optional) Google Workspace | Required only if restricting web app access to your domain |

### 3.2 Skills

- Basic familiarity with Google Apps Script editor  
- Ability to create a Google Cloud API key and enable APIs  
- (Optional) Understanding of Google Ads account/campaign IDs for CSV export configuration  

### 3.3 Source code

Clone or download the Radium repository. Required files from the `radium/` folder:

| File | Deploy as |
|------|-----------|
| `Code.js` | `Code.gs` (default script file) |
| `Page.html` | HTML file |
| `GlobalPage.html` | HTML file |
| `FileUtils.html` | HTML file |
| `HtmlUtils.html` | HTML file |
| `ShapesUtils.html` | HTML file |
| `Stylesheet.html` | HTML file |

### 3.4 Pre-deployment checklist

- [ ] Google account ready  
- [ ] Source files available locally or in repository  
- [ ] Google Cloud project created (or existing project selected)  
- [ ] Billing enabled on Cloud project (Maps API requires billing)  
- [ ] Decision made on web app access level (public vs. restricted)  
- [ ] (Optional) Spreadsheet template copied if using Spreadsheet export  

---

## 4. Google Cloud Setup (Maps API)

Radium requires the **Maps JavaScript API** for map rendering and geometry calculations (`computeDistanceBetween`, `computeOffset`).

### 4.1 Create or select a Cloud project

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Select an existing project or click **Create Project**.
3. Note the project name — you will attach the API key to this project.

### 4.2 Enable billing

Maps Platform APIs require an active billing account on the Cloud project.

1. Go to **Billing** in Cloud Console.
2. Link a billing account to your project if not already linked.

### 4.3 Enable Maps JavaScript API

1. Go to **APIs & Services → Library**.
2. Search for **Maps JavaScript API**.
3. Click **Enable**.

### 4.4 Create an API key

1. Go to **APIs & Services → Credentials**.
2. Click **Create Credentials → API key**.
3. Copy the generated key.

### 4.5 Restrict the API key (recommended)

Because the key is embedded in client-side HTML, apply restrictions:

| Restriction type | Recommended setting |
|------------------|-------------------|
| **Application restrictions** | HTTP referrers (websites) |
| **Website restrictions** | Add your Apps Script web app URL pattern, e.g. `https://script.google.com/*` and `https://*.googleusercontent.com/*` |
| **API restrictions** | Restrict to **Maps JavaScript API** only |

Save restrictions after adding them.

> **Note:** Apps Script web apps may load from Google-hosted domains. If the map fails to load after referrer restriction, temporarily broaden referrers for testing, then tighten once the exact origin is confirmed in browser developer tools.

---

## 5. Create the Apps Script Project

### 5.1 Open Apps Script

1. Visit [script.google.com](https://script.google.com/home/start).
2. Sign in with your Google account.
3. Click **New project** (or **Create new project**).

### 5.2 Name the project

1. Click **Untitled project** at the top.
2. Rename to **Project Radium** (or your preferred name).

### 5.3 Add server-side code

1. Open the default `Code.gs` file.
2. Delete any placeholder content.
3. Copy the entire contents of `Code.js` from the repository.
4. Paste into `Code.gs`.
5. Save (**Ctrl+S** / **Cmd+S**).

### 5.4 Add HTML files

Create six HTML files with **exact filenames** (case-sensitive):

| Step | Action |
|------|--------|
| 1 | Click **+** next to **Files** → **HTML** |
| 2 | Name the file (e.g. `Page`) — Apps Script adds `.html` automatically |
| 3 | Paste content from the matching repository file |
| 4 | Repeat for all six files |

Required HTML files:

```
Page.html
GlobalPage.html
FileUtils.html
HtmlUtils.html
ShapesUtils.html
Stylesheet.html
```

**Important:** Filenames must match exactly. `Page.html` is referenced by `doGet()` in `Code.gs`:

```javascript
const htmlTemplate = HtmlService.createTemplateFromFile('Page');
```

---

## 6. Configure the Application

All runtime configuration lives in **`GlobalPage.html`**. Open it in the Apps Script editor before deploying.

### 6.1 Required: Maps API key

Find the Maps script tag at the bottom of `GlobalPage.html`:

```html
<script
  src='https://maps.googleapis.com/maps/api/js?libraries=visualization,drawing,geometry&callback=initMap&key=[INSERT-API-KEY]'
  async defer></script>
```

Replace `[INSERT-API-KEY]` with your Google Cloud API key.

**Example:**

```html
key=AIzaSyBxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Save the file.

### 6.2 Optional: Project parameters

Edit the `projectParameters` object in `GlobalPage.html`:

```javascript
const projectParameters = {
  mapCenter: { lat: 51.5755855, lng: 7.643094500000004 },
  customRadius: 5,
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

| Parameter | When to set | Description |
|-----------|-------------|-------------|
| `mapCenter` | Recommended | Default map viewport before file upload; set near your primary market |
| `accountId` | Before CSV export | Google Ads account ID in downloaded CSV |
| `campaignName` | Before CSV export | Campaign name in downloaded CSV |
| `radiusUnit` | Rarely | Default `km` (miles not supported in current code) |
| `intersectionTreshold` | Optional | Default `90` — % coverage for Threshold Circle |
| `minRadius` | Optional | Default `3` km — minimum threshold search radius |
| `spreadsheetID` | If using Sheet export | Document ID from Spreadsheet URL |

### 6.3 Optional: Google Spreadsheet setup

For **Export to Spreadsheet** functionality:

1. Make a copy of the [Radium Spreadsheet template](https://docs.google.com/spreadsheets/d/1yLLgjJkvATAII_jJdAP4cIfqULB1dp99BPCl7zQvC9Q/edit?usp=sharing&resourcekey=0-boJqFBywVR5zYUdTUSOqvw).
2. Open your copy and copy the **Spreadsheet ID** from the URL:
   ```
   https://docs.google.com/spreadsheets/d/{SPREADSHEET_ID}/edit
   ```
3. Paste the ID into `projectParameters.spreadsheetID` in `GlobalPage.html`.
4. Ensure the deploying Google account has **Editor** access to the spreadsheet.

The template includes:

- **Locations** tab — stores area name → radius targeting mapping  
- **Targeting Settings** tab — used for Google Ads Editor export workflow  

---

## 7. Deploy as Web App

### 7.1 Start deployment

1. In the Apps Script editor, click **Deploy**.
2. Select **New deployment**.

### 7.2 Select deployment type

1. Click the gear icon next to **Select type**.
2. Choose **Web app**.

### 7.3 Configure deployment settings

| Setting | Recommended value | Notes |
|---------|-------------------|-------|
| **Description** | `Radium v1.0 - initial release` | Helps track versions |
| **Execute as** | **Me** (deploying user) | Required for Spreadsheet export; script runs with your permissions |
| **Who has access** | See Section 8 | Depends on use case |

### 7.4 Authorize the application

On first deployment, Google prompts for authorization:

1. Click **Authorize access**.
2. Select your Google account.
3. Review permissions (Apps Script, Spreadsheet access if used).
4. Click **Advanced → Go to Project Radium (unsafe)** if shown for unverified apps.
5. Click **Allow**.

### 7.5 Complete deployment

1. Click **Deploy**.
2. Copy the **Web app URL** from the deployment dialog.
3. Store the URL securely — this is what users open to access Radium.

Example URL format:

```
https://script.google.com/macros/s/AKfycb.../exec
```

---

## 8. Access Control Options

Choose **Who has access** based on your deployment scenario:

| Option | Use case |
|--------|----------|
| **Only myself** | Personal testing |
| **Anyone within [your domain]** | Internal agency or company tool (Google Workspace) |
| **Anyone with Google account** | Authenticated external users |
| **Anyone** | Public tool; no Google sign-in required to open |

### 8.1 Security implications

| Access level | Maps API key | Data privacy |
|--------------|--------------|--------------|
| Anyone | Key visible in page source; restrict in Cloud Console | No server-side storage of uploads |
| Domain-restricted | Same; add domain referrers | Same |
| Execute as Me | Spreadsheet writes use deployer's account | Deployer must maintain Sheet access |

---

## 9. Post-Deployment Verification

Run these checks after deployment to confirm the installation is successful.

### 9.1 Smoke test checklist

| # | Test | Expected result | Pass |
|---|------|-----------------|------|
| 1 | Open web app URL in browser | Page loads with header "Project Radium" | ☐ |
| 2 | Map renders | Google Map visible in left pane (terrain view) | ☐ |
| 3 | Upload KML | Use `samples/sample_map.kml`; polygons appear in red | ☐ |
| 4 | Area dropdown | Shows area codes (e.g. `Bar`, `Mad`, `Sev`) | ☐ |
| 5 | Metrics table | Radius, intersection, waste values populated | ☐ |
| 6 | Display shapes | Toggling circle checkboxes draws overlays | ☐ |
| 7 | Download CSV | File `{name}-calculated.csv` downloads | ☐ |
| 8 | Upload CSV | Use `samples/sample_csv.csv`; circles load | ☐ |
| 9 | Export to Spreadsheet | (If configured) Locations tab updates | ☐ |

### 9.2 Common verification failures

| Symptom | Likely cause |
|---------|--------------|
| Blank map area | Missing or invalid API key; Maps API not enabled |
| "This page didn't load Google Maps correctly" | Billing not enabled; API key restrictions too strict |
| KML upload error | Invalid KML format; compare with sample file |
| Spreadsheet export alert | Invalid `spreadsheetID`; deployer lacks edit access |
| Controls stay disabled | JavaScript error; check browser console (F12) |

---

## 10. Updating and Redeploying

When you change code or configuration, create a **new deployment version** so the web app URL serves updated code.

### 10.1 Update workflow

```
Edit code in Apps Script editor
        │
        ▼
Save all files
        │
        ▼
Deploy → Manage deployments
        │
        ▼
Edit (pencil icon) on active deployment
        │
        ▼
Version → New version
        │
        ▼
Deploy
```

### 10.2 Version management tips

- Add meaningful descriptions for each version (e.g. `v1.1 - updated map center`).
- The web app URL remains the same; only the deployment version changes.
- Test in an incognito window after redeploying to avoid cached assets.
- For breaking changes, notify users and update internal documentation.

### 10.3 Configuration-only updates

Changes to `GlobalPage.html` (API key, `projectParameters`) require redeployment to take effect for end users.

---

## 11. Deployment Architecture Reference

```
┌──────────────────────────────────────────────────────────────┐
│ DEPLOYMENT TOPOLOGY                                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Developer Machine / Repository                              │
│       │                                                      │
│       │ Copy source files                                    │
│       ▼                                                      │
│  Google Apps Script Project                                  │
│       ├── Code.gs                                            │
│       └── 6 × HTML files                                     │
│       │                                                      │
│       │ Deploy → Web App                                     │
│       ▼                                                      │
│  Web App URL (script.google.com/.../exec)                    │
│       │                                                      │
│       ├──▶ Maps JavaScript API (Google Cloud)                │
│       ├──▶ CDN libraries (JSTS, PapaParse, MDL)              │
│       └──▶ Google Sheets (optional, on export)               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

For component-level detail, see [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## 12. Environment Considerations

Radium does not use separate dev/staging/prod Apps Script projects by default. Recommended patterns:

### 12.1 Single project (simple)

One Apps Script project, one deployment URL. Suitable for small teams and agencies.

### 12.2 Dual project (recommended for teams)

| Environment | Purpose | Access |
|-------------|---------|--------|
| **Radium Dev** | Testing configuration and code changes | Administrators only |
| **Radium Prod** | Live user access | Campaign managers |

Use separate Maps API keys per environment with appropriate referrer restrictions.

### 12.3 Multi-client agency pattern

One deployed web app serves all clients. Each session is stateless — no client data is stored on the server. Clients download their own CSV exports locally.

Optional: separate Spreadsheet copies per client with client-specific `spreadsheetID` (requires separate deployments or manual config swap).

---

## 13. Permissions and OAuth Scopes

On authorization, Apps Script requests scopes based on used services:

| Service | Used for |
|---------|----------|
| Apps Script runtime | Web app execution |
| Google Sheets | `exportToSpreadsheet()` (if used) |
| External URL fetch | CDN library loading (client-side) |

Users opening the web app do not need Spreadsheet access unless they use Spreadsheet export — but the **deploying user** must have edit access to the target spreadsheet.

---

## 14. Troubleshooting Guide

### 14.1 Deployment and authorization

| Problem | Solution |
|---------|----------|
| Authorization loop | Clear browser cookies; re-authorize; ensure correct Google account |
| "You do not have permission" | Check **Who has access** setting on deployment |
| Deployment button greyed out | Save all files; resolve syntax errors in editor |

### 14.2 Maps API

| Problem | Solution |
|---------|----------|
| Map not loading | Verify API key in `GlobalPage.html`; enable Maps JavaScript API |
| RefererNotAllowedMapError | Add correct referrers to API key restrictions |
| Billing error | Enable billing on Cloud project |

### 14.3 Spreadsheet export

| Problem | Solution |
|---------|----------|
| Alert about spreadsheet ID | Set valid `spreadsheetID` in `GlobalPage.html` |
| Permission denied | Grant deployer Editor access to spreadsheet |
| Sheet not found | Ensure **Locations** tab exists (use template copy) |

### 14.4 File upload

| Problem | Solution |
|---------|----------|
| KML format error | Validate against `samples/sample_map.kml` |
| CSV rows missing | Check semicolon delimiter and column order |
| 30 MB limit | Reduce file size or split areas |

---

## 15. Rollback Procedure

If a deployment introduces issues:

1. Go to **Deploy → Manage deployments**.
2. Click the **Edit** (pencil) icon on the active deployment.
3. Change **Version** to a previous known-good version.
4. Click **Deploy**.
5. Verify using the smoke test checklist (Section 9).

If no good version exists, restore code from repository/git history in the Apps Script editor, save, and deploy as a new version.

---

## 16. Security Hardening Checklist

Post-deployment security review:

- [ ] Maps API key restricted to Maps JavaScript API only  
- [ ] HTTP referrer restrictions applied to API key  
- [ ] Web app access set to minimum required level  
- [ ] Spreadsheet shared only with authorized users  
- [ ] `accountId` in config does not expose sensitive credentials (it is a Ads account ID, not a secret)  
- [ ] Deployment owned by a service or team account (not individual employee) for production  
- [ ] Billing alerts configured on Google Cloud project  

---

## 17. Deployment Deliverables

After successful deployment, record and share:

| Deliverable | Example |
|-------------|---------|
| Web app URL | `https://script.google.com/macros/s/.../exec` |
| Apps Script project link | `https://script.google.com/home/projects/.../edit` |
| Google Cloud project ID | `my-company-maps` |
| Maps API key ID | (from Cloud Console Credentials) |
| Spreadsheet URL | (if configured) |
| Deployment version | `v1.0 - 2026-06-26` |
| Access policy | e.g. "Anyone within company domain" |

---

## 18. Related Documents

| Document | Description |
|----------|-------------|
| [PROCESS.md](./PROCESS.md) | End-to-end process after deployment |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | System architecture and data flow |
| [CLOUD_COST.md](./CLOUD_COST.md) | Cloud services, pricing, and cost optimization |
| [USER_MANUAL.md](./USER_MANUAL.md) | End-user guide for campaign managers |
| [CONFIGURATION_GUIDE.md](./CONFIGURATION_GUIDE.md) | Parameter reference and customization |
| [README.md](../README.md) | User guide and feature documentation |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | Contribution guidelines |

---

## 19. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-06-26 | — | Initial deployment document |
