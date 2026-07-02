# Radium — Cloud Cost Document

**Project:** Radius Geo Targeting (Radium)  
**Document type:** Cloud Cost Document  
**Version:** 1.0  
**Last updated:** June 26, 2026  

---

## 1. Purpose

This document describes the cloud services used by **Project Radium**, what drives cost, expected spend by usage scenario, free-tier limits, and recommendations for monitoring and optimization.

**Audience:** Platform administrators, finance stakeholders, and agency operators planning Radium deployments.

**Important:** Google Cloud and Maps Platform pricing change periodically. Verify current rates on the [Google Maps Platform pricing page](https://developers.google.com/maps/billing-and-pricing/pricing) before budgeting. Figures in this document reflect pricing structure as of **March 2025** Google Maps Platform changes.

---

## 2. Executive Summary

| Finding | Detail |
|---------|--------|
| **Primary cost driver** | Google Maps JavaScript API (Dynamic Maps) |
| **Hosting cost** | Google Apps Script web app — **$0 direct charge** (quota-based) |
| **Optional storage cost** | Google Sheets — **$0** for typical Radium usage |
| **Typical small-team cost** | **$0/month** (within free map load threshold) |
| **Billing requirement** | Google Cloud billing account **required** even when usage stays free |
| **Google Ads spend** | Separate from Radium infrastructure; not covered here |

Radium is intentionally lightweight: geospatial computation runs in the browser. The server only parses KML and optionally writes to Sheets. For most agency and single-advertiser deployments, **monthly cloud cost is zero** if map loads stay under the free threshold.

---

## 3. Cloud Services Inventory

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        RADium COST STACK                                │
├──────────────────────┬──────────────┬─────────────┬─────────────────────┤
│ Service              │ Required?    │ Direct cost │ Cost driver         │
├──────────────────────┼──────────────┼─────────────┼─────────────────────┤
│ Google Apps Script   │ Yes          │ $0          │ Quotas only         │
│ Maps JavaScript API  │ Yes          │ Pay-as-go   │ Map loads           │
│ Google Cloud Billing │ Yes          │ $0 min*     │ Required to enable  │
│ Google Sheets        │ Optional     │ $0          │ Spreadsheet export  │
│ CDN libraries        │ Yes          │ $0          │ Third-party CDNs    │
│ Google Ads           │ Downstream   │ Ad spend    │ Not Radium infra    │
└──────────────────────┴──────────────┴─────────────┴─────────────────────┘

* Billing account required; no minimum charge if usage stays within free tiers.
```

### 3.1 Services Radium does **not** use (no cost)

| Service | Notes |
|---------|-------|
| Google Cloud Run / Compute Engine | No custom server deployment |
| Cloud Storage | No file persistence on server |
| BigQuery | Not used in default codebase (optional future extension) |
| Geocoding API | Coordinates come from KML/CSV input |
| Places API | Not used |
| Directions / Routes API | Not used |
| Firebase | Not used |

---

## 4. Cost Drivers in Detail

### 4.1 Google Maps JavaScript API (primary)

Radium loads the Maps JavaScript API on every web app session:

```html
<!-- GlobalPage.html -->
<script src='https://maps.googleapis.com/maps/api/js?libraries=visualization,drawing,geometry&callback=initMap&key=...'>
```

**Billable SKU:** Dynamic Maps (Essentials category)

**What counts as a billable event:**

| User action | Map loads billed | Notes |
|-------------|------------------|-------|
| Open web app URL | **1 load** | Map initializes via `initMap()` |
| Browser refresh | **1 load** | New page session |
| Upload KML or CSV | **0 additional** | Uses existing map instance |
| Toggle shapes / change area | **0 additional** | Client-side overlays only |
| Download CSV | **0** | Fully client-side |
| Export to Spreadsheet | **0 additional** | Server RPC; no new map load |

**Client-side geometry** (`computeDistanceBetween`, `computeOffset`) is included in the Maps JavaScript API session — no separate Geocoding or Routes charges.

#### Pricing structure (March 2025 onward)

Google replaced the former **$200/month recurring credit** with **per-SKU free monthly thresholds**.

| Dynamic Maps tier | Free monthly amount | Cost per 1,000 loads (after free tier) |
|-------------------|---------------------|----------------------------------------|
| 1 – 10,000 loads | **Free** | — |
| 10,001 – 100,000 | — | **$7.00** |
| 100,001 – 500,000 | — | **$5.60** |
| 500,001 – 1,000,000 | — | **$4.20** |
| 1,000,001 – 5,000,000 | — | **$2.10** |
| 5,000,000+ | — | **$0.53** |

Volume discounts apply automatically across all projects linked to the same billing account.

**Reference:** [Google Maps Platform pricing](https://developers.google.com/maps/billing-and-pricing/pricing)

---

### 4.2 Google Apps Script (hosting)

Radium runs as an Apps Script **Web App**. Google does not charge per execution for standard Apps Script usage.

| Aspect | Cost |
|--------|------|
| Web app hosting | $0 |
| `doGet()` page serve | $0 |
| `parseXml()` per KML upload | $0 |
| `exportToSpreadsheet()` per export | $0 |

**Quota limits apply** (not monetary charges). Exceeding quotas causes errors, not invoices.

#### Relevant Apps Script quotas

| Quota | Consumer (@gmail.com) | Google Workspace |
|-------|-------------------------|------------------|
| Script execution time (per run) | 6 minutes | 6 minutes |
| Web app response time | ~30 seconds | ~30 seconds |
| URL Fetch calls / day | 20,000 | 100,000 |
| Spreadsheet read/write | Within daily service limits | Higher limits |

Radium server-side calls per typical session:

| Operation | Server calls | Typical frequency |
|-----------|--------------|-------------------|
| Page load (`doGet`) | 1 | Once per session |
| KML upload (`parseXml`) | 1 | Once per KML file |
| Spreadsheet export | 1 | Optional, on user action |

**Conclusion:** Normal Radium usage stays well within Apps Script quotas. Cost remains **$0**.

**Reference:** [Apps Script quotas](https://developers.google.com/apps-script/guides/services/quotas)

---

### 4.3 Google Sheets (optional)

Used only when **Export to Spreadsheet** is configured.

| Operation | Cost |
|-----------|------|
| Read **Locations** tab | $0 |
| Write merged rows | $0 |
| Spreadsheet storage | $0 (within Google account limits) |

Sheets API usage via `SpreadsheetApp` is included with Google account / Workspace. No incremental Radium infrastructure charge.

**Prerequisite:** Deploying user must have Editor access to the target spreadsheet.

---

### 4.4 Third-party CDN libraries (no Google charge)

Loaded from external CDNs in `Page.html`:

| Library | Source | Google Cloud cost |
|---------|--------|-------------------|
| JSTS 2.2.2 | cdnjs.cloudflare.com | $0 |
| d3-polygon 1.0.3 | cdnjs.cloudflare.com | $0 |
| PapaParse 4.1.1 | cdnjs.cloudflare.com | $0 |
| Material Design Lite | getmdl.io | $0 |
| Google Fonts (Roboto) | fonts.googleapis.com | $0 |

These are not billed through your Google Cloud project. Availability depends on third-party CDN uptime.

---

### 4.5 Google Ads (downstream, not infrastructure)

Radium generates targeting settings consumed by Google Ads. **Ad spend is separate** from Radium cloud costs and depends on campaign budgets, not tool usage.

---

## 5. Cost Estimation Scenarios

### 5.1 Formula

```
Monthly Maps cost =
  MAX(0, (Total map loads − 10,000)) × (tier price per 1,000 loads)
```

Each unique page open or refresh = **1 map load**.

### 5.2 Scenario table

Assumes one deployment, one Maps API key, all usage on same billing account.

| Scenario | Users | Sessions/user/month | Map loads/month | Est. monthly cost |
|----------|-------|---------------------|-----------------|-------------------|
| **Solo advertiser** | 1 | 10 | 10 | **$0** |
| **Small agency team** | 5 | 20 | 100 | **$0** |
| **Active agency** | 20 | 25 | 500 | **$0** |
| **Multi-client shared tool** | 100 | 15 | 1,500 | **$0** |
| **High-traffic public app** | 500 | 30 | 15,000 | **~$35** |
| **Enterprise-wide rollout** | 2,000 | 20 | 40,000 | **~$210** |
| **Very high volume** | 10,000 | 12 | 120,000 | **~$770** |

#### Calculation examples

**15,000 loads/month:**

```
Billable loads = 15,000 − 10,000 = 5,000
Cost = (5,000 / 1,000) × $7.00 = $35.00/month
```

**40,000 loads/month:**

```
Billable loads = 40,000 − 10,000 = 30,000
Cost = (30,000 / 1,000) × $7.00 = $210.00/month
```

**120,000 loads/month (volume tier applies):**

```
First 90,000 billable (10,001–100,000 tier): 90 × $7.00 = $630.00
Next 20,000 billable (100,001–500,000 tier): 20 × $5.60 = $112.00
Total ≈ $742–770/month (depending on aggregation)
```

### 5.3 Annual cost summary (typical deployments)

| Deployment profile | Est. annual cloud cost |
|--------------------|------------------------|
| Internal tool (< 500 loads/mo) | **$0** |
| Agency tool (< 5,000 loads/mo) | **$0** |
| Public web app (15,000 loads/mo) | **~$420/year** |
| Large organization (40,000 loads/mo) | **~$2,520/year** |

Apps Script and Sheets add **$0** in all scenarios above.

---

## 6. Total Cost of Ownership (TCO)

### 6.1 One-time costs

| Item | Cost |
|------|------|
| Radium source code | $0 (Apache 2.0 open source) |
| Initial deployment labor | Internal staff time (~1 hour per README) |
| Google Cloud project setup | $0 |
| Spreadsheet template copy | $0 |

### 6.2 Recurring costs

| Item | Typical cost | Notes |
|------|--------------|-------|
| Maps JavaScript API | $0 – variable | See Section 5 |
| Apps Script hosting | $0 | — |
| Google Sheets storage | $0 | Optional feature |
| Google Workspace (if used) | Per-user license | Required only for domain-restricted access; not Radium-specific |
| Administrator maintenance | Internal labor | Redeployments, key rotation |

### 6.3 Hidden / indirect costs

| Item | Impact |
|------|--------|
| **Billing account requirement** | Credit card on file even for $0 usage months |
| **Developer time for API key management** | Key rotation, referrer restrictions |
| **Support for quota errors** | Rare; large KML files or high concurrent export volume |
| **CDN dependency risk** | No direct cost; potential outage if CDN unavailable |

---

## 7. Free Tier and Quota Summary

| Service | Free allowance | Resets |
|---------|----------------|--------|
| Dynamic Maps (Maps JS API) | 10,000 loads/month | 1st of month, midnight PT |
| Apps Script execution | Within daily quotas | Daily (PT) |
| Google Sheets API (via SpreadsheetApp) | Account limits | Daily |
| CDN libraries | Unlimited (provider-dependent) | — |

### 7.1 When you stay at $0

You pay **nothing** for Maps API when:

- Total map loads ≤ **10,000 per month** (per billing account aggregation)
- No other Maps SKUs are enabled on the same key/project

For most Radium deployments (agency internal tool, single advertiser), this threshold is sufficient.

---

## 8. Cost Optimization Recommendations

### 8.1 Maps API

| Recommendation | Benefit |
|----------------|---------|
| **Restrict API key** to Maps JavaScript API only | Prevents accidental use of billable SKUs (Geocoding, Places) |
| **Apply HTTP referrer restrictions** | Blocks unauthorized key use on other sites |
| **Use domain-restricted web app access** | Limits who can trigger map loads |
| **Avoid "Anyone" public access** unless needed | Reduces unexpected load from crawlers or shared links |
| **Separate API keys per environment** | Dev/test loads don't mix with production billing |
| **Educate users: refresh sparingly** | Each refresh = new billable map load |
| **Do not embed Radium in iframes on high-traffic sites** | Each embed visitor may trigger a load |

### 8.2 Apps Script

| Recommendation | Benefit |
|----------------|---------|
| Parse CSV client-side (already default) | Avoids unnecessary server RPC |
| Batch Spreadsheet writes (already default) | Stays within Sheets quotas |
| Use LockService if extending for concurrent exports | Prevents quota spikes (future customization) |

### 8.3 Operational

| Recommendation | Benefit |
|----------------|---------|
| Set **Google Cloud budget alerts** at $10, $50, $100 | Early warning before overage |
| Review **Maps Platform usage dashboard** monthly | Track load trends |
| Document web app URL distribution policy | Control who generates loads |
| Use **one production deployment** per organization | Consolidates billing under one key |

---

## 9. Billing Setup and Monitoring

### 9.1 Required billing setup

1. Create or link a **Google Cloud billing account** to your project.
2. Enable **Maps JavaScript API**.
3. Create and restrict an API key.
4. Insert key into `GlobalPage.html` (see [DEPLOYMENT.md](./DEPLOYMENT.md)).

Billing is required even if monthly cost is $0.

### 9.2 Recommended monitoring

| Tool | Purpose |
|------|---------|
| [Google Cloud Console → Billing → Budgets & alerts](https://console.cloud.google.com/billing) | Set monthly budget thresholds |
| [Google Cloud Console → APIs & Services → Dashboard](https://console.cloud.google.com/apis/dashboard) | Monitor Maps JavaScript API requests |
| [Maps Platform → Metrics](https://console.cloud.google.com/google/maps-apis) | View Dynamic Maps usage by SKU |
| Billing export to BigQuery (optional) | Advanced cost analysis |

### 9.3 Suggested budget alerts

| Alert threshold | Action |
|-----------------|--------|
| $0.01 | Confirm billing pipeline works |
| $25 | Review unexpected usage spike |
| $100 | Investigate key leakage or public abuse |
| $500 | Restrict key; audit access policy |

---

## 10. Multi-Deployment Cost Model

Agencies may deploy separate Radium instances per client or region.

| Model | Maps API keys | Billing | Typical cost |
|-------|---------------|---------|--------------|
| **Single shared deployment** | 1 key | Aggregated loads | Lowest; free tier shared |
| **Dev + Prod deployments** | 2 keys | Same billing account | Dev loads count toward total |
| **Per-client deployments** | N keys | Same billing account | All loads aggregate for volume discounts |
| **Per-client Cloud projects** | N keys | Separate billing | Separate free tiers (10k each)* |

\* Separate projects may each receive their own free tier, but increase management overhead. Google aggregates volume discounts per billing account, not per project.

---

## 11. Optional Extension Costs (Future)

The README describes optional automations not in the default codebase:

| Extension | Additional services | Estimated cost impact |
|-----------|---------------------|----------------------|
| Scheduled Drive folder scan | Apps Script triggers, Drive API | $0 (within quotas) |
| BigQuery output storage | BigQuery insert/query | **Variable** — storage + query bytes |
| Google Ads API direct upload | Ads API | $0 API fee; ad spend separate |
| Cloud Run backend replacement | Cloud Run, Cloud Storage | **Variable** — replaces Apps Script for heavy workloads |

These are **not required** for standard Radium operation.

---

## 12. Cost Comparison with Alternatives

| Approach | Infrastructure cost | Notes |
|----------|---------------------|-------|
| **Radium (Apps Script)** | $0 – low | Best for low-to-medium traffic |
| Custom web app on Cloud Run | ~$5–50+/month | Higher ops; no 6-min limit |
| Desktop GIS + manual Ads entry | $0 cloud | High labor cost |
| Third-party geo targeting SaaS | Vendor subscription | Faster setup; recurring license fee |

Radium's cost advantage is highest for teams already on Google Workspace with moderate usage.

---

## 13. Risk Register (Cost-Related)

| Risk | Likelihood | Cost impact | Mitigation |
|------|------------|-------------|------------|
| API key exposed publicly | Medium | High | Referrer + API restrictions |
| Public "Anyone" deployment goes viral | Low | High | Restrict access; budget alerts |
| User repeatedly refreshes during testing | Medium | Low | Use dev key for testing |
| Accidental enablement of paid Maps SKUs on same key | Low | Medium | API restriction to Maps JS only |
| March 2025+ pricing change | Ongoing | Variable | Review Google pricing quarterly |
| CDN outage | Low | $0 (availability, not cost) | Self-host libraries if critical |

---

## 14. Cost FAQ

**Q: Can I use Radium without a credit card?**  
A: No. Maps JavaScript API requires a billing account on Google Cloud, even if usage stays within the free tier.

**Q: Does uploading a large KML file increase cost?**  
A: No direct Maps cost. Large files may slow client-side processing. KML parsing uses one Apps Script call (free).

**Q: Does each targeting area add map loads?**  
A: No. One map load per page session regardless of area count.

**Q: Is Spreadsheet export billable?**  
A: Not through Maps API. Sheets operations are free within account quotas.

**Q: Do we pay for Google Ads Editor import?**  
A: No. CSV import into Ads Editor has no Radium-related cloud charge.

**Q: What changed in March 2025 pricing?**  
A: The $200/month universal credit was replaced by **10,000 free Dynamic Maps loads per month** per SKU. Small Radium deployments often remain at $0.

**Q: Can I buy more Apps Script quota?**  
A: No self-serve quota purchase. For extreme volume, migrate heavy processing to Google Cloud.

---

## 15. Related Documents

| Document | Description |
|----------|-------------|
| [DEPLOYMENT.md](./DEPLOYMENT.md) | API key setup and billing prerequisites |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Services and integration points |
| [PROCESS.md](./PROCESS.md) | Operational workflow |
| [USER_MANUAL.md](./USER_MANUAL.md) | End-user guide for campaign managers |
| [CONFIGURATION_GUIDE.md](./CONFIGURATION_GUIDE.md) | Parameter reference and customization |
| [README.md](../README.md) | Feature overview |

**External references:**

- [Google Maps Platform pricing](https://developers.google.com/maps/billing-and-pricing/pricing)
- [Maps Platform March 2025 changes](https://developers.google.com/maps/billing-and-pricing/march-2025)
- [Apps Script quotas](https://developers.google.com/apps-script/guides/services/quotas)
- [Google Cloud billing budgets](https://cloud.google.com/billing/docs/how-to/budgets)

---

## 16. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-06-26 | — | Initial cloud cost document |
