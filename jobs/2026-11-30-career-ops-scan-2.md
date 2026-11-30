# Salesforce / Agentforce scan, 2026-11-30 (second run, scan history saved)

Candidate: Salesforce Developer, about 3 years (Apex, LWC, Agentforce, Data Cloud), Accenture, Hyderabad. Target ₹12–18 LPA.
Scope: Hyderabad (any mode) or remote roles open to people in India. 2–5 years is a fit, 4–5 years is a stretch (flagged), and 6+ years or Lead/Architect/Manager is dropped.

This is the second scan today. The first one is `jobs/2026-11-30-career-ops-scan.md`. That run was a dry run, so it saved nothing. **This run saved the scan history** to `career-ops-data/data/` (`scan-history.tsv`, `pipeline.md`, `scan-runs.tsv`, `portal-health.tsv`). From now on, a scan only reports roles that weren't seen before.

## How this was run

- `node doctor.mjs --json`: `onboardingNeeded: false`. Two warnings:
  - `modes/_brief.md` is still the shipped template. That affects triage and evaluation, not scanning.
  - The Playwright MCP isn't configured.
- `node scan.mjs --since 45 --quiet` ran in save mode, not as a dry run.
- I read each kept role's details from the employer's own job board (Greenhouse or Lever).
- I checked whether each kept role is still open with `node check-liveness.mjs`. All 5 are open.

### Scanner summary

| | Count |
|---|---|
| Companies scanned / job boards | 120 / 6 |
| Postings fetched | 14,816 |
| Removed by title filter | 14,619 |
| Removed by location | 61 |
| Removed by age (>45 days) | 40 |
| Duplicates | 18 |
| **New offers saved to the pipeline** | **78** |
| Stated years (labels only) | 29 in band, 28 above band, 21 not stated |
| **Kept after my filter (Hyderabad or remote India, 2–5 yrs, Salesforce dev)** | **5** |

### Per source

| Source | Fetched | Title | Location | Age | Already seen | New |
|---|---|---|---|---|---|---|
| Tracked companies | 12,785 | 12,589 | 60 | 40 | 18 | 78 |
| Himalayas | 200 | 200 | 0 | 0 | 0 | 0 |
| Jobicy | 1,580 | 1,580 | 0 | 0 | 0 | 0 |
| Remote OK | 100 | 100 | 0 | 0 | 0 | 0 |
| Remotive | 15 | 15 | 0 | 0 | 0 | 0 |
| We Work Remotely | 100 | 100 | 0 | 0 | 0 | 0 |
| Working Nomads | 36 | 35 | 1 | 0 | 0 | 0 |
| **Total** | **14,816** | **14,619** | **61** | **40** | **18** | **78** |

No remote job board had a matching Salesforce role.

### Failed, blocked or partly read

- **23 boards failed on network errors**, even after a retry: ByteDance, DeepSeek, Retool, Gem, Factorial, Productsup, Channable, Remote, Nortal, Diabolocom, Ratehub, Shiji Group, BMW Group, CARIAD, AMCS Group, Allianz, Bolt, Klarna, Bit2Me, Naturgy, Templafy, Freshworks and CloudBees.
  - The scanner says it fetches these directly instead of through the proxy. I didn't change any network settings.
  - None of them are Salesforce-focused employers.
- **18 companies have no supported job board** and need web search: OpenAI, LivePerson, Talkdesk, Twilio, Genesys, Langfuse, Cognigy, Make.com, Vinted, Revolut, Bosch, Shopify, Aiven, Zendesk, MessageBird, Tiqets, Zep AI and Maxim AI.
- **Partly read:** Himalayas stopped at its 10-page cap (200 postings). Jobgether stopped at its 30-page cap (3,000 postings).
- **Live but no postings:** Ada, Lakera.
- **Blocked by the proxy:** the Litmos Greenhouse API (`boards-api.eu.greenhouse.io`) returned nothing. I read the public Litmos page instead, and `check-liveness` confirmed the role through the API path. The first run today also found Blue Yonder's careers site, Naukri, LinkedIn, Indeed, freehire and getmereferred blocked. I didn't retry them this run.

Fit legend: ⭐⭐⭐ strong · ⭐⭐ good / small stretch · ⭐ stretch.

---

## A. Agentforce / Salesforce AI roles

| Fit | Company | Title | Location / mode | Exp. asked | Salary | Status | Verified | Link |
|---|---|---|---|---|---|---|---|---|
| ⭐⭐⭐ | NeuraFlash (Accenture) | Salesforce Sr. Developer, AI & Agentforce | Remote India: Bengaluru, Chennai, Gurugram, **Hyderabad**, Noida or Pune only | 3+ yrs Apex/LWC/JS, Data 360, Agentforce agents | not stated | Still open | 2026-11-30 | [Greenhouse 6270164004](https://job-boards.greenhouse.io/neuraflash/jobs/6270164004) |
| ⭐⭐⭐ | NeuraFlash (Accenture) | Sr. Developer, AI and Agentforce (AI acceleration team) | Remote India: same cities, **Hyderabad** included | 3+ yrs Apex/LWC/JS, Data 360, Agentforce; prototyping new AI work | not stated | Still open | 2026-11-30 | [Greenhouse 6231611004](https://job-boards.greenhouse.io/neuraflash/jobs/6231611004) |
| ⭐⭐⭐ | Litmos | Senior Salesforce Developer | India (city and mode not stated on the posting) | 3+ yrs (Apex, LWC, SOQL, Flows); builds Agentforce for go-to-market workflows; Data Cloud preferred | **₹20–28 LPA + 10% bonus** (above the ₹12–18 target) | Still open | 2026-11-30 | [Greenhouse 5020392101](https://job-boards.eu.greenhouse.io/litmos/jobs/5020392101) |

**NeuraFlash is part of Accenture.** You're an Accenture employee, so use Accenture's internal transfer or referral route for both NeuraFlash roles, not the public Greenhouse link.

## B. Salesforce Developer (Apex/LWC) roles

| Fit | Company | Title | Location / mode | Exp. asked | Salary | Status | Verified | Link |
|---|---|---|---|---|---|---|---|---|
| ⭐⭐ | AHEAD | Engineer - Salesforce | Remote, India | 3+ yrs Salesforce development (also CPQ, Billing, MuleSoft) | not stated | Still open | 2026-11-30 | [Lever](https://jobs.lever.co/thinkahead/5d265b59-fb4f-48f7-844c-cb68e4962bd5) |
| ⭐ | NeuraFlash (Accenture) | Product Developer, Salesforce | Remote India: Bangalore, **Hyderabad**, Pune or Delhi only | **4+ yrs (stretch)**; Agentforce, Service Cloud Voice a plus | not stated | Still open | 2026-11-30 | [Greenhouse 6228534004](https://job-boards.greenhouse.io/neuraflash/jobs/6228534004) |

No role is NEW compared with this morning's report. All 5 roles there are still open.

---

## Changes since this morning (`2026-11-30-career-ops-scan.md`)

- **Closed:** none. All 5 roles from that report are still open (Greenhouse/Lever API, 2026-11-30).
- **New details:** the Litmos posting now shows a salary range of **₹20–28 LPA plus a 10% bonus**. This morning it was listed as "not stated". The posting says only "India"; this morning's report called it "hybrid", but the current page doesn't name a city or work mode.
- **Also seen and dropped:**
  - AHEAD, Senior Software Engineer - Salesforce, remote India: asks for 6+ yrs.
  - Glean, Salesforce Developer: Bangalore, and its JD says 7+ yrs.
  - Salesforce, Senior Technical Consultant/Developer, Health Cloud, Hyderabad: 6+ yrs.
  - Salesforce, Senior Technical Consultant, Life Sciences, Hyderabad: 5+ yrs.
  - Salesforce Agentforce Technical Manager, Hyderabad: manager role.
  - Novartis CRM (Salesforce) Operations, Data Lead and Manager, Hyderabad: lead/manager operations roles.
  - The remaining Salesforce India roles are architect, manager or director roles. NeuraFlash, Jobgether and other Salesforce roles are US, Canada, Colombia, Brazil, Japan or Taiwan only.
- **Unconfirmed leads from this morning** (Blue Yonder Data Cloud & Agentforce, ANI Calls, Consult Asia, Exelo, Andor Tech, AT&T, CGI): the scanner doesn't cover these, so they're still unverified. Check them on each employer's own careers site.

## Apply first

1. **NeuraFlash, Salesforce Sr. Developer, AI & Agentforce** (6270164004). This is the closest match: 3+ yrs, Agentforce, Data 360, Apex/LWC, and Hyderabad is allowed. Use the Accenture internal route.
2. **NeuraFlash, Sr. Developer, AI and Agentforce** (6231611004). Same profile, on the AI acceleration team. Same internal route.
3. **Litmos, Senior Salesforce Developer.** 3+ yrs and Agentforce work. The ₹20–28 LPA range is above your target. Ask about city and work mode early.
4. **AHEAD, Engineer - Salesforce.** Remote India, 3+ yrs. A plain Apex/LWC role.
5. **NeuraFlash, Product Developer, Salesforce.** Asks for 4+ yrs, so it's a stretch, but it uses Agentforce and allows Hyderabad. Use the internal route.

Nothing was applied to, submitted or contacted.
