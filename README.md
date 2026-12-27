# Prospect Intelligence Hub · work sample by Narissara Khomkhai

For the **Executive Director of Prospect Development**, Harvard Alumni Affairs and Development (UDAS), requisition **004544SR**.

- `index.html` · **the visual brief**, the page to open first: one decision, three steps, four named measures (assignment, coverage, speed, School service) and one picture for each of the six areas of the role
- `details.html` · the full details: 38 sections, every exhibit, record, report and source
- `career-profile.html` · the experience behind it
- `AAD_ProspectDev_Walkthrough.mp4` · the 3-minute walkthrough, shown on the visual brief and the career profile. Keep it in the same folder. A new video with the same file name replaces it, with no other change.
- `AAD_ProspectDev_Brief.pdf` · the two-page brief, for print and email. The visual brief links to it, so keep them together.
- `AAD_ProspectDev_Records.xlsx` · sample records for import and export, with a dashboard, a score check, an import check and a demo sign-in. Keep it beside the two pages; both link to it.

## The visual brief (`index.html`)
Built for a reader with two minutes, and for one who wants to click. Both pages hold the same 6,001 synthetic records, so every count agrees.
- **Headline:** the decision first (wait to announce the $1.6B initiative), then the three steps that lift the odds from 52% to 66% by June 30, and the largest goal that passes the 70% line ($1.55B with the steps, $1.45B today). A chart shows every goal from $1.2B to $2.0B.
- **Timeline:** every date is illustrative. Day 1 is January 4, 2027.
- **Every number, block, person and place opens its cases.** A case list shows who is current (has a gift officer), future (no gift officer yet) or on hold. It can be searched, sorted, downloaded and acted on: assign, record the lead School, or ask for a brief.
- **Scores show their arithmetic.** A chance of a gift is ten signals times their weights, with a curve, a range and a try-it. A review priority is six parts out of 100: each part shows what the record holds, the points earned and the rule behind them. The weights are a starting proposal, and the page says so. The campaign odds show their four steps and all 2,000 simulated totals.
- **Map:** world, continents, countries and U.S. states, with current and future counts, today or after the plan. Places outside the United States show what to check first.
- **Six pictures, one for each area of the posting,** each with a next step, who, when and a measure. Tasks can be ticked, options chosen, and an AI draft edited and released only after a person checks it.
- **Signals to decide on:** seven synthetic facts from news, events and colleagues. Each shows its evidence, the question to ask first and what a yes would change (rating, chance, goal odds). Confirm, look further, hold or set a reminder. One post about a family matter is kept out on purpose.
- **Who should lead a shared prospect:** a suggested route, the points behind it for both Schools, and a short message to edit and copy. The points open the conversation, and two directors agree the lead.
- **The prospect brief:** every record shows where its brief stands, who writes it, who checks it, who receives it and when. The brief itself opens in one popup: what the record shows (with sources), what is not known yet, what to take care with and how to open the first contact. It is released only after each line is checked.
- **What could stop the plan:** six risks, each measured in goal odds by the same simulation. The reader sets how likely each one is, and the order moves.
- **Gates before a public goal:** six measures with what closes each one, and three that only campaign leadership can answer.
- **My steps:** opens on the three steps, each with what it adds, who does it, by when and one button. Everything else done in the visit reads the same way: done, what happens next, who, by when, undo. It can be copied as a numbered message or downloaded. Nothing is sent or stored.
- **Links shared before December 25, 2026** (for example `#lead:l2`) open the same section in `details.html`. `details.html#prof:p1:P-26806` opens one record.
- To rebuild: `node src/map/build_shapes.mjs <folder with the map packages>` (only if the shapes change), `python3 src/build.py`, `python3 src/brief/data.py`, then `python3 src/brief/build_brief.py`.

# Full details (`details.html`)

## The first screen
- **One decision:** the $1.6B campaign decision, with today's odds and the 90-day plan. Three bars show the simulated odds today, the modeled odds with the proposed projects, and the 70% review threshold, next to the recommendation and one button, "Explore the campaign decision".
- **Four numbers:** cleared $5M+ prospects with no gift officer, the coverage gap at 3:1, research on time and School agreements at risk, with a note that the first two count different groups.
- **Three exhibits:** (1) Campaign readiness, with a work-package simulation, simulation noise, assumption range and sensitivity, (2) One Harvard prospect development, with shared prospects by School, a double-counting check, governance and donor trust, (3) Portfolio and resource allocation, an operating map of four programs and every project with Benefits, Capacity, Risk and Milestones lenses and the trade-offs.
- **More from this sample:** one button opens the six areas, research, peers, RACI, the year wheel, the automation and AI plan, the 96 scenarios and the dated decisions. Menus and the Full index reach everything too.
- **Popups hold the details.** Every tile, number, source and in-page step opens in place. A popup opened from a popup has a Back button. Sources open as popups with what they say, the kind of evidence and the date, never as outside links.

## How it is organized
- **Start here row:** Leadership view (the AVP, and the landing page), This role, Gift officer view, Team view, Prospect profile, Reports.
- **Section bar:** six areas that follow the posting's thirteen responsibilities in its own order. Each menu lists the responsibilities first, then the related sections in other views.
- **This role:** one section per responsibility, opening with the posting's exact words.
- **Governance and standards** under every section: one closed panel that opens in place, with tabs for SMARTER, AA&D values (from the posting), SWOT and One Harvard (what the Schools keep, what is shared, how it is coordinated, how we know it works). Related procedures are linked separately below it (owner, trigger, steps, standard time, check, escalation).
- **Viewing as:** switch roles to see access change. One access matrix (Who sees what) governs every view, section, popup, report and admin action. This is a demonstration in a static page, not security; in practice Harvard's identity system and the CRM's roles would enforce it.
- **Prospect numbers:** every number opens its own synthetic record: brief, research requests, scores and reasons, relationships, owner and moves, communication history, sensitive notes (by role) and audit trail. Eight records are written in full, one for each point in the relationship.
- **Full index:** organized by the posting's six areas (job responsibilities, then working sections). Search, or filter by type and by audience. Governance text is searchable but shown inside its parent section, not as separate entries.
- **Section menus:** each lists the posting's job responsibilities, then the working sections whose home is that area. Every section appears in exactly one menu, with no numbers. Each section carries a short breadcrumb (view › area).

## What is real and what is not
Every prospect, School, gift officer and figure is **synthetic**, generated from a fixed seed, so every reader sees the same numbers. Schools are lettered, not named. Published facts open their sources in popups (136 sources: Harvard's own postings, Gazette, Crimson, Harvard Magazine and financial reports, Apra, CASE, PMI, peer universities and labeled vendor surveys) and were checked December 21 and 22, 2026. Items no public source confirms (who holds the UDAS AVP role, team size, Harvard's clearance policy) are left out on purpose. It is a proposal, not an approved plan, and holds no real donor data.

## Methods
- **Predictive model:** logistic regression on ten giving and engagement signals, trained on 4,201 of 6,001 synthetic records and tested on the other 1,800 (6,000 generated records plus the featured record, P-20614). Reported as AUC (ranking strength, not accuracy), decile lift, Brier score and calibration by decile. No age, gender, race or zip code.
- **Capacity:** one definition for every count, chart and list ($5M and up, $1M and up, $250K and up, $100K and up).
- **Campaign feasibility:** the goal is an adjustable input (default $1.6B, illustrative). The gift range chart, prospects needed, readiness checklist and the odds recalculate together. 2,000 simulated five-year campaigns (the estimate settles by 1,000 runs; simulation noise about ±2 pp), with common random numbers so a change to one group of prospects shows its own effect, and held prospects excluded; the three-year model score is scaled for the horizon and by pipeline stage, and the page says it would need calibration on past campaigns before real use.
- **Service:** six research request types with standards in business days (weekends and an illustrative University holiday calendar skipped); completed on-time and open overdue reported separately; six-check release gate.
- **School agreements:** hours logged against each fee-based agreement, contract value at an illustrative hourly rate, pace to June 30, exhaustion date, unfunded service and the decision due.
- **Portfolio, programs and projects:** four programs, fifteen change projects and one ongoing workstream (PJ7, quarterly portfolio reviews). Under Schools and resources, with a shortcut from Direction and team.
  - **Prioritize and decide:** five weighted criteria re-rank the projects. Each project can be approved, accelerated, continued to its next gate, deferred or stopped (privacy and compliance work is protected). Every decision recalculates project hours, peak team load, FY27 spend, dependent milestones, benefits and the simulated campaign odds.
  - **Program contribution maps:** how each project's target adds up to its program's benefit. PJ4 is split into two work packages (principal gift opportunities, and campaign coverage gaps at the levels short of 3:1), and both feed the PJ8 readiness simulation.
  - **Project records:** every project number opens its own record with scope, schedule, money, dependencies, change control, acceptance, benefits, and a 90-day stabilization for system changes.
  - **Capacity:** monthly load by team, options to test (delay PJ15, move PJ16, borrow improvement time, protect service in peak months) and a recommended leveling, calendar 2027 hours reconciled with the FY27 and FY28 budgets, and the FY27 variance split into recurring savings, timing, deferred spending and uncommitted contingency.
  - **Stage gates:** a tailored model informed by PMI's standards (PMI does not prescribe these five gates). Status reads as readiness to start, since nothing has started as of December 21, 2026.
- **The situation, from published sources:** where the role sits in AA&D and UDAS, FY2024 to FY2026 giving and federal research revenue, the 2025 to 2026 changes, and what they mean for prospect development (marked as my reading).
- **Evidence in each responsibility:** benchmarks against the plan (portfolio size, research ratio, conversion, Ohio State's rating-band ratios), Harvard's last campaign and five peer campaigns, AI adoption and Harvard's approved-tool and data-level rules, and the privacy rules that apply to donor information.
- **End page on every section:** the takeaway, the decision or ask, the projects that deliver it, the evidence, and a button to the next section.
- **Team help:** nine common situations, each with its procedure and a ready message.

