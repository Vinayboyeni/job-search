# Salesforce / Agentforce jobs across India and remote, 2026-11-30

The search now covers **any city in India (any work mode) plus remote roles open to people in India**. Before, it covered only Hyderabad or remote.
Experience rules: 2–5 yrs is a fit, 4–5+ yrs is a stretch (flagged), and 6+ yrs or Lead/Architect/Manager roles are dropped. Agentforce and Data Cloud roles rank above plain Apex/LWC roles.

## What changed in your settings

- `career-ops-data/portals.yml` → `location_filter.allow` now includes the major Indian cities: Bangalore/Bengaluru, Pune, Chennai, Mumbai, Gurgaon/Gurugram, Noida, Delhi, Kolkata, Ahmedabad, Kochi, Jaipur, Indore, Coimbatore, Chandigarh and Thiruvananthapuram.
  - Before this, a posting whose location said just "Bangalore" (with no "India") was dropped.
- `career-ops-data/modes/_profile.md` and `config/profile.yml`: the location rule now accepts any Indian city in any mode, with Hyderabad or remote as a small plus.

## How this was run

1. I re-ran `node scan.mjs --since 45 --quiet` with the wider location filter. It checked 120 companies and 6 remote job boards, and found **1 new role**: Sitetracker, Senior Salesforce Engineer, Bangalore. Everything else was already in this morning's scan history.
2. I re-checked all 79 saved offers against the all-India rule. The earlier run's location filter already allowed anything containing "India", so only Sitetracker was new.
3. I ran three web searches for Agentforce and Salesforce developer roles across India. I checked every result on the employer's own job board.
   - **Closed (404):** Chainguard (India remote), Appfire, JumpCloud, FormativGroup, Valtech Senior Developer, two Jobgether India roles, and an older NeuraFlash posting (6206511004).
4. I checked every role listed below with `node check-liveness.mjs` or the employer's job-board API on 2026-11-30. All are open.

Fit legend: ⭐⭐⭐ strong · ⭐⭐ good / small stretch · ⭐ stretch.

---

## A. Agentforce / Salesforce AI roles

| Fit | Company | Title | Location / mode | Exp. asked | Salary | Status | Link |
|---|---|---|---|---|---|---|---|
| ⭐⭐⭐ | NeuraFlash (Accenture) | Salesforce Sr. Developer, AI & Agentforce | Remote India: Bengaluru, Chennai, Gurugram, Hyderabad, Noida or Pune | 3+ yrs Apex/LWC/JS, Data 360, Agentforce | not stated | Still open | [Greenhouse](https://job-boards.greenhouse.io/neuraflash/jobs/6270164004) |
| ⭐⭐⭐ | NeuraFlash (Accenture) | Sr. Developer, AI and Agentforce | Remote India: same cities | 3+ yrs Apex/LWC/JS, Data 360, Agentforce | not stated | Still open | [Greenhouse](https://job-boards.greenhouse.io/neuraflash/jobs/6231611004) |
| ⭐⭐⭐ | Litmos | Senior Salesforce Developer | India (city and mode not stated) | 3+ yrs Apex/LWC/SOQL/Flows; builds Agentforce; Data Cloud preferred | **₹20–28 LPA + 10% bonus** | Still open | [Greenhouse](https://job-boards.eu.greenhouse.io/litmos/jobs/5020392101) |
| ⭐ | Salesforce | Senior Salesforce Technical Consultant – Life Sciences | Hyderabad or Bangalore | **5+ yrs (stretch)**, 3+ yrs client-facing; Agentforce delivery | not stated | Still open | [Workday JR358505](https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/India---Hyderabad/Salesforce-Technical-Consultant---Life-Sciences_JR358505) |

## B. Salesforce Developer (Apex/LWC) roles

| Fit | Company | Title | Location / mode | Exp. asked | Salary | Status | Link |
|---|---|---|---|---|---|---|---|
| ⭐⭐ | AHEAD | Engineer - Salesforce | Remote, India | 3+ yrs (also CPQ, Billing, MuleSoft) | not stated | Still open | [Lever](https://jobs.lever.co/thinkahead/5d265b59-fb4f-48f7-844c-cb68e4962bd5) |
| ⭐⭐ | Sitetracker | Senior Salesforce Engineer | **Bangalore, hybrid** | years not stated; senior Apex/LWC (Queueable, Platform Events, Git) | not stated | **NEW** (dropped this morning by the old location filter) | [Lever](https://jobs.lever.co/sitetracker/8a970319-683c-4e73-9f4b-83174cda070f) |
| ⭐ | NeuraFlash (Accenture) | Product Developer, Salesforce | Remote India: Bangalore, Hyderabad, Pune or Delhi | **4+ yrs (stretch)**; Agentforce, Service Cloud Voice | not stated | Still open | [Greenhouse](https://job-boards.greenhouse.io/neuraflash/jobs/6228534004) |
| ⭐ | KnowBe4 | Snr. Salesforce Developer | **Bengaluru** (on-site/hybrid per title) | **5+ yrs (stretch)** Apex, Visualforce, Lightning | not stated | **NEW** (from web search) | [Greenhouse](https://job-boards.greenhouse.io/knowbe4/jobs/8883452002) |
| ⭐ | Salesforce | Senior Technical Consultant (B2B Commerce Cloud mandatory) | Bangalore, Hyderabad, Pune or Gurgaon | **5+ yrs (stretch)**, B2B Commerce required | not stated | Still open | [Workday JR368748](https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/India---Bangalore/Salesforce-Senior-Technical-Consultant--SF-B2B-Commerce-Cloud-exp-mandatory-_JR368748) |

**NeuraFlash is part of Accenture.** You're an Accenture employee, so use Accenture's internal transfer route for the NeuraFlash roles, not the public link.

## Checked and dropped

- **Experience too high:**
  - Glean, Salesforce Developer, Bangalore: 7+ yrs.
  - Valtech, Salesforce Service Cloud Developer and Marketing Cloud Developer, Bengaluru: 6+ yrs.
  - AHEAD, Senior Software Engineer - Salesforce, remote India: 6+ yrs.
  - Salesforce, Senior Technical Consultant/Developer, Health Cloud, Hyderabad: 6+ yrs as Lead Developer.
  - Salesforce, Senior Technical Consultant (Core/Industry Clouds), Mumbai/Gurgaon: prefers 6+ yrs.
- **Seniority:** all other Salesforce India roles are architect, manager, director or project-manager roles. Valtech's Lead Salesforce Testing role is a testing lead.
- **Too old (>45 days):** three Weekday Salesforce Developer roles in Mumbai (posted 11–19 Sep) and Glean's Lead Salesforce Developer role.

## Unconfirmed leads (the employer's site was blocked or not checked)

| Lead | Notes |
|---|---|
| Cognizant: Salesforce Agentforce Developer, Chennai | 4–6 yrs, listed 6 Nov. The proxy blocked Cognizant's careers site, so I couldn't confirm it. [cognizant](https://careers.cognizant.com/india-en/jobs/00070984239/salesforce-agentforce-developer/) |
| PwC Acceleration Centers: Salesforce Data Cloud & Agentforce Developer, Bengaluru | Seen only on an aggregator. [expertini](https://in.expertini.com/jobs/job/salesforce-data-cloud-agentforce-developer-bengaluru-pwc-acceleration-centers-5a04ae76e641/amp/) |
| KPMG India: Salesforce Data Cloud Developer, Pune | Seen only on an aggregator |
| Number 11: Salesforce Developer (Agentforce), Gurugram/Bengaluru/Pune | 5–10 yrs, ₹15–26 LPA, per foundit. [foundit](https://www.foundit.in/job/salesforce-developer-agent-force-number-11-gurgaon-gurugram-34488670) |
| NTT DATA: Agentforce Developer, India | 3+ yrs, per Glassdoor. [glassdoor](https://www.glassdoor.co.in/Job/india-agentforce-developer-jobs-SRCH_IL.0,5_IN115_KO6,26.htm) |
| Blue Yonder: Salesforce Engineer, Data Cloud & Agentforce, Hyderabad | Carried over from this morning's report; still unverified |

## Apply first

1. **NeuraFlash, Salesforce Sr. Developer, AI & Agentforce** (6270164004). Use the Accenture internal route.
2. **NeuraFlash, Sr. Developer, AI and Agentforce** (6231611004). Use the Accenture internal route.
3. **Litmos, Senior Salesforce Developer.** ₹20–28 LPA, with Agentforce work.
4. **AHEAD, Engineer - Salesforce.** Remote India, 3+ yrs.
5. **Sitetracker, Senior Salesforce Engineer.** Bangalore hybrid, a strong Apex/LWC role. Newly in scope now that the search covers all of India.

Nothing was applied to, submitted or contacted.
