# Salesforce / Agentforce scan, verified against live ATS data (2026-11-28)

Candidate: Salesforce Developer, about 3 years (Apex, LWC, Agentforce, Data Cloud). Based in Hyderabad. Target ₹12–18 LPA.
Scope: Hyderabad (any mode), or remote roles open to people in India. Focus 1 is Agentforce, focus 2 is Apex/LWC.

## Summary

**How this was produced.** career-ops was cloned and `npm install` succeeded. The session's permission classifier then **blocked running career-ops scripts** (`doctor.mjs`, `scan.mjs`, `check-liveness.mjs`). So the zero-token scanner did **not** run, `onboardingNeeded` was not confirmed, and no `data/scan-history.tsv` was written. Instead:

- Discovery used career-ops' Level 3 method: four web searches for postings from the last ~30 days.
- Liveness and details came straight from the public ATS APIs that `scan.mjs` itself calls: Greenhouse board API, Lever postings API and Salesforce's Workday CXS API. Remote-board APIs were also queried. Every role listed below was confirmed open from the employer's own ATS on 2026-11-28.

| Source | Result |
|---|---|
| Greenhouse: NeuraFlash board | 45 Salesforce titles. 3 kept (India-remote, Hyderabad eligible). The rest are architect, manager or US/Canada/Colombia roles. |
| Greenhouse EU: Litmos | Both earlier postings redirect to `?error=true`, so they are **closed** |
| Lever: AHEAD (thinkahead) | 2 India-remote Salesforce roles. 1 kept; the other asks for 6+ years. |
| Lever: Jobgether | 23 Salesforce titles, **none** India-eligible (US/Brazil/EU/Canada) |
| Lever: Smart Working Solutions | No Salesforce roles left. The earlier posting returns 404, so it is **closed**. |
| Workday: Salesforce | 1 kept (MTS, Hyderabad). Others in Hyderabad are architect, manager or Marketing Cloud consultant (5–8 yrs). |
| Remotive API | 0 Salesforce roles. All 5 earlier Remotive links return **410 Gone**. |
| RemoteOK, Jobicy APIs | 0 Salesforce roles |
| Workable | Both earlier postings redirect to `not_found`, so they are **closed**. Board listing was rate-limited (429). |
| Web search (4 queries) | Mostly aggregator re-posts of roles above, plus several on hosts the proxy blocks (see below) |

**Not reachable / not checked:**
- Refused by the network proxy: getmereferred.com, freehire.me, jobs.concentrix.com, jobs.accel.com, jobs.experian.com, careers.ey.com, career.luxoft.com, in.indeed.com, ichgcp.net, k2partnering.com, att.jobs.
- 403 from the site itself: themuse.com, foundit.in.
- Rate-limited: Himalayas (needs an API key), Workable board listing.
- Not checked this run: WeWorkRemotely, Working Nomads, Novartis Workday, and the other `tracked_companies` in `portals.yml`. These need the full `scan.mjs` run.

**Salary:** none of the kept postings states a salary.

Fit legend: ⭐⭐⭐ strong (skills and years match) · ⭐⭐ good (small stretch) · ⭐ stretch.

---

## A. Agentforce roles

| Fit | Company | Title | Location / mode | Exp. asked | Salary | NEW / seen | Verified open | Link |
|---|---|---|---|---|---|---|---|---|
| ⭐⭐⭐ | NeuraFlash (Accenture) | Salesforce Sr. Developer, AI & Agentforce | Remote, India (Hyderabad among 6 eligible cities) | 3+ yrs Salesforce dev (Apex, LWC) | not stated | **NEW**: new req ID, first published 24 Nov 2026. Replaces the earlier ID 6013370004, which is now closed. | 2026-11-28 | [Greenhouse](https://job-boards.greenhouse.io/neuraflash/jobs/6270164004) |
| ⭐⭐⭐ | NeuraFlash (Accenture) | Sr. Developer, AI and Agentforce | Remote, India (Hyderabad among 6 eligible cities) | 3+ yrs Salesforce dev (Apex, LWC) | not stated | **NEW**: first published 4 Nov 2026 | 2026-11-28 | [Greenhouse](https://job-boards.greenhouse.io/neuraflash/jobs/6231611004) |
| ⭐⭐ | Salesforce | Member of Technical Staff, Software Engineering | Hyderabad (mode not stated) | **4–6 yrs** (stretch) | not stated | Probably the earlier "Salesforce/Agentforce Developer, MTS" (A2), re-posted today. Not confirmed. | 2026-11-28 (posted today) | [Workday](https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/India---Hyderabad/Member-of-Technical-Staff--Software-Engineering_JR356805) |

The Salesforce MTS description covers Agentforce, Data Cloud, Apex and LWC. Only the 4–6 year band makes it a stretch.

## B. Salesforce Developer roles (Apex / LWC)

| Fit | Company | Title | Location / mode | Exp. asked | Salary | NEW / seen | Verified open | Link |
|---|---|---|---|---|---|---|---|---|
| ⭐⭐ | AHEAD | Engineer - Salesforce | Remote, India | 3+ yrs | not stated | **NEW**: created 10 Nov 2026 | 2026-11-28 | [Lever](https://jobs.lever.co/thinkahead/5d265b59-fb4f-48f7-844c-cb68e4962bd5) |
| ⭐ | NeuraFlash (Accenture) | Product Developer, Salesforce | Remote, India (Bangalore, **Hyderabad**, Pune or Delhi) | **4+ yrs** (stretch) | not stated | **NEW**: first published 19 Oct 2026 | 2026-11-28 | [Greenhouse](https://job-boards.greenhouse.io/neuraflash/jobs/6228534004) |

The AHEAD role is Apex/LWC plus CPQ, Billing and MuleSoft. CPQ and Billing are a skill gap, hence ⭐⭐.

**Dropped (open, but outside the rules):**
- AHEAD Senior Software Engineer - Salesforce: 6+ yrs.
- NeuraFlash Technical Architect, AI & Agentforce: 6+ yrs, architect.
- Salesforce Senior Technical Consultant, Hyderabad: Marketing Cloud, 5–8 yrs.
- All Salesforce/NeuraFlash Architect and Manager roles.

---

## Roles from the earlier list (`2026-11-28-salesforce-hyderabad-remote.md`)

| Earlier # | Role | Status now |
|---|---|---|
| A1 | NeuraFlash Sr. Developer, Data & AI (GH 6013370004) | **Closed** (404). Superseded by the two NEW NeuraFlash postings above. |
| A2 | Salesforce Agentforce Developer, MTS | themuse/foundit return 403. Probably the same req as the live JR356805 above. |
| A3 | Salesforce Developer (Apex, LWC), Business Technology | Not found in Salesforce Workday searches ("Apex LWC", "Business Technology Salesforce Developer"). **Probably closed.** |
| A4 | LTIMindtree Agentforce / Salesforce AI Developer | Unverified: host blocked by proxy |
| A5 | ANI Calls India Agentforce Developer | Unverified: foundit 403. It was already about 136 days old. |
| A6, A7 | XTGlobal, Blue5Green | Unverified: freehire.me blocked |
| A8 | Weekday (client) Salesforce Developer | **Closed** (Workable `not_found`) |
| A9–A10, A12–A14 | Concentrix, Airkit, Experian, EY, Luxoft | Unverified: hosts blocked by proxy |
| A11 | Engineering Square Experience Cloud Developer | Hirist page loads, but the role asks for 5–7 yrs, so it is dropped |
| B1 | Zensar Salesforce AI / Agentforce Developer | **Closed** (Remotive 410; Built In also says it was removed) |
| B2 | Walter Agentforce Developer (Indeed) | Unverified: Indeed blocked |
| B3 | Smart Working Solutions Salesforce Developer | **Closed** (Lever 404, no Salesforce roles left on the board) |
| B4 | Litmos Salesforce Developer (2 postings) | **Closed** (Greenhouse error redirect) |
| B5, B6, B9, B12 | JumpCloud, Genea, Zensar Senior, AND Digital | **Closed** (Remotive 410) |
| B7 | Charles River Agentforce Developer | Unverified: host blocked. It was dated Jan 2026, so probably stale. |
| B8 | K2 Partnering Agentforce Developer | Unverified: host blocked |
| B10 | ThinkAhead Senior Salesforce Developer (old ID) | **Closed** (404). AHEAD now has the two new roles above. |
| B11 | Haparz Agentforce Developer | Unverified (Glassdoor only). 4–8 yrs. |
| B13 | Alongside Salesforce Engineers | **Closed** (Workable `not_found`) |

**Leads from the new searches that could not be verified** (aggregator or blocked host; per career-ops' rule they stay UNCONFIRMED until the employer shows them):
- Andor Tech Salesforce Developer, Apex/LWC, Hyderabad hybrid, 3+ yrs (freehire.me)
- AT&T Salesforce Developer, Hyderabad, 3+ yrs Sales/Service Cloud (att.jobs)
- CGI Salesforce Developer, Hyderabad, 3+ yrs (Glassdoor snippet)
- Consult Asia Salesforce Developer, Apex/LWC/Data Cloud, Hyderabad (freehire.me)

Andor Tech and AT&T match the 3-year band well. Check them by hand on the employer sites.

---

## Apply first: top 5

1. **NeuraFlash, Salesforce Sr. Developer, AI & Agentforce** (GH 6270164004). Remote India, 3+ yrs, Agentforce-first, posted 4 days ago.
2. **NeuraFlash, Sr. Developer, AI and Agentforce** (GH 6231611004). Same team and profile. Apply to whichever fits better, or both if NeuraFlash allows.
3. **Salesforce, MTS Software Engineering, Hyderabad** (JR356805). Agentforce, Data Cloud, Apex and LWC. A stretch at 4–6 yrs, but posted today.
4. **AHEAD, Engineer - Salesforce**. Remote India, 3+ yrs. Be ready to address the CPQ/Billing gap.
5. **NeuraFlash, Product Developer, Salesforce**. Remote India, Hyderabad eligible, 4+ yrs (stretch).

None of these states a salary, so ask about the ₹12–18 LPA target early.
