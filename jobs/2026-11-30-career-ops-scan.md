# Salesforce / Agentforce scan, 2026-11-30 (career-ops scanner)

Candidate: Salesforce Developer, about 3 years (Apex, LWC, Agentforce, Data Cloud). Based in Hyderabad. Target ₹12–18 LPA.
Scope: Hyderabad (any mode) or remote roles open to people in India. 2–5 years is a fit, 4–5 is a stretch, and 6+ years or Lead/Architect/Manager is dropped.

## How this was run

- `node doctor.mjs --json`: `onboardingNeeded: false`. One warning: `modes/_brief.md` is still the shipped template. That affects later triage and evaluation, not the scan.
- `node scan.mjs --dry-run --since 45` (career-ops' zero-token scanner) ran over 120 companies and 6 remote job boards. It ran as a **dry run** because the save run was blocked by the session's permission rules, so **no scan history was written**. The next scan will see these roles as new again.
- I read each candidate role's details (years, location, skills) straight from the employer's own job board.
- Two extra web searches looked for postings from this week.

### Scanner summary

| | Count |
|---|---|
| Postings fetched | 14,823 |
| Removed by title filter | 14,626 |
| Removed by location | 61 |
| Removed by age (>45 days) | 40 |
| Duplicates | 18 |
| **Passed all filters** | **78** |
| Of those, Salesforce roles in Hyderabad or remote India within 2–5 years | **5** (below) |

Most of the other 73 are Salesforce architect, manager or director roles in India, or roles in other countries (Jobgether, NeuraFlash US/Canada/Colombia).

**Remote boards:** Himalayas (200), Jobicy (1,589), Remote OK (100), Remotive (15), WeWorkRemotely (100) and Working Nomads (36). **None** had a matching Salesforce role.

**Failed or not covered:**
- 24 boards failed on network errors, then were retried. They're mostly non-Salesforce companies (ByteDance, Retool, Klarna, Freshworks and others).
- 18 companies have no supported job board and need web search: OpenAI, Twilio, Zendesk, Genesys and others.
- Blocked by the network proxy: Blue Yonder's careers site, the Litmos API (its public page was readable), Naukri, LinkedIn, Indeed, freehire and getmereferred.

**Salary:** none of the kept roles states one.

Fit legend: ⭐⭐⭐ strong · ⭐⭐ good / small stretch · ⭐ stretch.

---

## A. Agentforce roles

| Fit | Company | Title | Location / mode | Exp. asked | Salary | Status | Verified | Link |
|---|---|---|---|---|---|---|---|---|
| ⭐⭐⭐ | NeuraFlash (Accenture) | Salesforce Sr. Developer, AI & Agentforce | Remote India (Hyderabad eligible) | 3+ yrs | not stated | Still open (seen 28 Nov) | 2026-11-30 | [Greenhouse](https://job-boards.greenhouse.io/neuraflash/jobs/6270164004) |
| ⭐⭐⭐ | NeuraFlash (Accenture) | Sr. Developer, AI and Agentforce | Remote India (Hyderabad eligible) | 3+ yrs | not stated | Still open (seen 28 Nov) | 2026-11-30 | [Greenhouse](https://job-boards.greenhouse.io/neuraflash/jobs/6231611004) |
| ⭐⭐⭐ | Litmos | Senior Salesforce Developer | India, hybrid (city not stated) | 3+ yrs (Apex, LWC, SOQL, Flows) | not stated | **NEW**. The JD mentions Agentforce, Data Cloud and Service Cloud. | 2026-11-30 | [Greenhouse](https://job-boards.eu.greenhouse.io/litmos/jobs/5020392101) |

You're an Accenture employee, so ask about internal transfer before applying to NeuraFlash through the public link.

## B. Salesforce Developer roles

| Fit | Company | Title | Location / mode | Exp. asked | Salary | Status | Verified | Link |
|---|---|---|---|---|---|---|---|---|
| ⭐⭐ | AHEAD | Engineer - Salesforce | Remote India | 3+ yrs (also CPQ, Billing, MuleSoft) | not stated | Still open (seen 28 Nov) | 2026-11-30 | [Lever](https://jobs.lever.co/thinkahead/5d265b59-fb4f-48f7-844c-cb68e4962bd5) |
| ⭐ | NeuraFlash (Accenture) | Product Developer, Salesforce | Remote India (Hyderabad eligible) | 4+ yrs (stretch) | not stated | Still open (seen 28 Nov) | 2026-11-30 | [Greenhouse](https://job-boards.greenhouse.io/neuraflash/jobs/6228534004) |

---

## Changes since the 28 Nov scan

- **Closed:** Salesforce, Member of Technical Staff, Hyderabad (JR356805). It's gone from Salesforce's job search and the posting returns 403.
- **New, kept:** Litmos Senior Salesforce Developer (above).
- **New, dropped:**
  - Glean, Salesforce Developer: Bangalore, not remote.
  - Sitetracker, Senior Salesforce Engineer: Bangalore hybrid.
  - Salesforce, Senior Technical Consultant/Developer, Health Cloud, Hyderabad: 6+ yrs.
  - Salesforce, Senior Technical Consultant, Life Sciences, Hyderabad: 5+ yrs.
  - Novartis, CRM Platform (Salesforce) Operations, Data Lead and Manager, Hyderabad: lead/manager operations roles.
  - Working Nomads, Proxify Senior Salesforce Developer: CET time zone only.

## Unconfirmed leads from web search

These come from aggregator sites or sites the proxy blocks. career-ops treats them as unconfirmed until the employer's own site shows them, so check each one there.

| Lead | Notes |
|---|---|
| Blue Yonder: Salesforce Engineer, Data Cloud & Agentforce, Hyderabad | Says "2–5 yrs" but also asks for 5+ yrs of Salesforce platform experience. About 60 days old. [jobaaj](https://www.jobaaj.com/job/blue-yonder-salesforce-engineer-data-cloud-agentforce-hyderabad-india-2-to-5-years-1835237). Worth checking on Blue Yonder's careers site. |
| ANI Calls India: Salesforce Agentforce Developer, Hyderabad on-site | 1–2 yrs Agentforce, 2–5 yrs total. Old posting. [foundit](https://www.foundit.in/job/salesforce-agentforce-developer-ani-calls-india-private-limited-hyderabad-secunderabad-telangana-59055367) |
| Consult Asia: Salesforce Developer (Apex, LWC, Data Cloud), Hyderabad | Posted 29 Oct. [freehire](https://freehire.me/jobs/salesforce-developer-apex-lwc-data-cloud-hyderabad-consult-asia-tjheaixb) |
| Exelo Technologies: Apex & LWC developer, Hyderabad in-person | About 6 days old, from Glassdoor search |
| Andor Tech, AT&T, CGI: Salesforce Developer, Hyderabad, 3+ yrs | From the 28 Nov searches, still unverified |

## Apply first

1. **Litmos, Senior Salesforce Developer.** 3+ yrs, Agentforce and Data Cloud in the JD. Ask which city early.
2. **NeuraFlash, Salesforce Sr. Developer, AI & Agentforce** (6270164004). Use the Accenture internal route.
3. **NeuraFlash, Sr. Developer, AI and Agentforce** (6231611004). Same team.
4. **AHEAD, Engineer - Salesforce.** Remote India, 3+ yrs.
5. **Blue Yonder, Salesforce Engineer, Data Cloud & Agentforce.** Only if it's live on Blue Yonder's own careers site.
