# Notion Facebook-Ads Dashboard — Setup Guide

A self-contained HTML dashboard that fetches lead-gen Facebook Ads data from a Google Sheet (acting as a JSON API) and renders inline inside Notion.

```
Facebook Ads ──► Make.com ──► Google Sheet ──► opensheet.elk.sh ──► index.html ──► Notion /embed
```

Sister of [`notion-leadgen-dashboard`](https://github.com/stefandtwomey-maker/notion-leadgen-dashboard) — same pattern, different ad platform. Both dashboards read from the **same Google Sheet** but different tabs.

---

## What you have now

- **`index.html`** — single-file dashboard. Fetches from a Google Sheet via opensheet.elk.sh. Falls back to sample data if the sheet is empty or not yet public.
- **Source sheet:** [Lead Gen — Notion Dashboard Source](https://docs.google.com/spreadsheets/d/13MOGJ5D-XNiaDLgEk7LaoaWZ-r87_Tlk4coYG71J4FE/edit)
  - Sheet ID: `13MOGJ5D-XNiaDLgEk7LaoaWZ-r87_Tlk4coYG71J4FE`
  - Tab expected by this dashboard: `Daily Log FB` (separate from the Google Ads tab `Daily Log`)

---

## Step 1 — Create the `Daily Log FB` tab

Open the source sheet and add a new tab named **`Daily Log FB`** (case-sensitive — must match `DATA_TAB` in `index.html`).

Row 1 (frozen headers):

| Col | Header | Example | Notes |
|-----|--------|---------|-------|
| A | `Date` | `2026-05-24` | YYYY-MM-DD preferred |
| B | `Campaign` | `Lead Gen — Cold Audience` | Full campaign name from Meta Ads Manager |
| C | `Type` | `Facebook` | Or campaign objective: `Lead Generation` / `Conversions` / `Traffic` |
| D | `Status` | `Active` | Active / Paused |
| E | `Spend` | `124.50` | EUR, no currency symbol |
| F | `Impressions` | `4820` | |
| G | `Reach` | `3210` | Unique users reached |
| H | `Clicks` | `186` | Inline link clicks |
| I | `Purchases` | `4` | Or leads, depending on optimisation event |
| J | `Purchase Value` | `420.00` | Action value EUR |
| K | `ROAS` | `3.4` | website_purchase_roas from Meta |
| L | `CPP` | `31.10` | Cost per purchase/conversion |

(The dashboard primarily uses A–H + I as "Leads" — extra columns are kept in the sheet for richer reporting.)

---

## Step 2 — Share the sheet

Already done if you set this up for the Google Ads sister dashboard. If not:

1. Open the source sheet → **Share** (top right).
2. Set **General access → "Anyone with the link" → Viewer.** This is what makes opensheet.elk.sh able to fetch the data as JSON.

---

## Step 3 — Deploy

The dashboard is auto-deployed to Vercel from this GitHub repo. Push to `main` → Vercel rebuilds automatically.

URL (filled in after first deploy): `https://notion-fb-ads-dashboard.vercel.app` (or whatever Vercel assigns).

---

## Step 4 — Embed in Notion

1. Open the Notion page where you want the dashboard.
2. Type `/embed` and press Enter.
3. Paste the Vercel URL.
4. Click **Embed link**. Resize as needed.

Notion will iframe the dashboard inline. Every page view re-fetches from the Sheet, so changes appear within a minute of Make.com writing a row.

---

## Step 5 — Make.com scenario

Use the **"Fearless Facebook Ads Report"** scenario (cloned from "Fearless Google Ads Report"). It uses the `facebook-insights:GetAdAccountInsights` module — fill in your Business Manager, Ad Account, and Campaign IDs once, then enable.

Pipeline:
1. **Facebook Insights → Get Ad Account Insights** — level=campaign, date_preset=yesterday, fields include spend, impressions, reach, clicks, inline_link_clicks, actions, action_values, website_purchase_roas
2. **Tools → Set multiple variables** — `spend_eur`, `purchases_int`, `purchase_value_eur`, `roas`, `cpp_eur` (note: `cpp_eur` should live in a 2nd Set Variables module since it references the first set)
3. **Google Sheets → Add a Row** — destination: `Daily Log FB` tab in the sheet above

---

## Troubleshooting

**Badge stays "Sample data":**
- The `Daily Log FB` tab doesn't exist yet, or has zero rows.
- Sheet isn't shared as "Anyone with the link → Viewer".
- Tab name mismatch — must be exactly `Daily Log FB`.

**Make.com writes 0 purchases every day:**
- Facebook action attribution windows differ — confirm in Ads Manager that the campaign actually has purchase events tracked.
- The Make scenario extracts `purchase` from the `actions` array — for lead-gen campaigns it might be `lead` or `offsite_conversion.fb_pixel_lead`. Adjust the `purchases_int` formula in the Set Variables module.

**Notion embed shows but is tiny:**
- Resize handle on the embed block. The dashboard is responsive down to ~360 px wide.
