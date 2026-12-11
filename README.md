# BinSight — Campus Recycling Prototype

**Find which outdoor bins get contaminated, try one fix, and prove whether it worked — in weeks, not at the yearly audit.**

BinSight is a product concept for campus recycling. This repository holds the clickable prototype (Rev 2), interactive 3D models of the hardware, screenshots, a walkthrough PDF, the product understanding document and the **final integrated product report**.

**▶ Live prototype: https://binsightneu.netlify.app** — best viewed on a laptop.
**📄 Final report:** [docs/BinSight-Final-Report.pdf](docs/BinSight-Final-Report.pdf) (EMGT 6750, Group 3, Dec 9, 2026)
**🧊 3D hardware:** [module CAD model](prototype/3d/BinSight-CAD-Model.html) · [station walkthrough](prototype/3d/BinSight-3D-Station.html)

![Overview screen](docs/screens/01_overview.png)

> **Status:** concept / prototype, Rev 2. All data is sample data. There is no backend and no real AI — the screens simulate what a pilot would show.
>
> **Recommendation from the final report: MODIFY.** In testing, trust in the data held (4 of 5 participants held off on uncertain data) but action did not (2 of 5 reached a logged change without help). Next step is a gated one-semester pilot at 2–4 outdoor stations, after fixing the hand-off from recommendation to action and re-testing it.

---

## Contents

- [The product in 30 seconds](#the-product-in-30-seconds)
- [Final report: findings and recommendation](#final-report-findings-and-recommendation)
- [What changed in Rev 2](#what-changed-in-rev-2)
- [Hardware in 3D](#hardware-in-3d)
- [Run the prototype](#run-the-prototype)
- [Screen map](#screen-map)
- [The test scenario](#the-test-scenario)
- [Product rules the screens follow](#product-rules-the-screens-follow)
- [What the prototype tests](#what-the-prototype-tests)
- [Repository structure](#repository-structure)
- [How the screens are built](#how-the-screens-are-built)
- [Known gaps and open questions](#known-gaps-and-open-questions)
- [Next steps](#next-steps)
- [Team](#team)

---

## The product in 30 seconds

| | |
| --- | --- |
| **Problem** | Public bins make the wrong choice the easiest one, and the university only learns about contamination from one audit a year or a rejected load — too late, and with no link to a station, item or time. |
| **Main user and customer** | The campus Materials and Recycling lead (persona: **Marcus**). |
| **Affected user** | Students and visitors at the bin (persona: **Maya**). She does nothing new — no app, no scan, no screen. |
| **How it works** | A small camera module clips inside existing bins and records *what* goes in, never *who*. Each week Marcus sees a station-by-station view, **one recommended fix** with evidence and an owner, and a fair before-and-after check against an unchanged comparison station. |
| **Business model** | Paid one-semester pilot, then a yearly fee per station (hardware, maintenance, updates included). |
| **Success (North Star)** | Recycling Correct-Sort Rate from weighed hand audits. Pilot target: contamination at changed stations falls **≥30% below their own baseline** and beats the comparison station, without pushing recyclables into the trash. |
| **MVP** | A gated one-semester pilot: 17 MVP user stories (of 25) and 20 MVP requirements (of 27 in the PRD). Sensor findings are shown only after a **≥90% accuracy gate**; otherwise the station runs on manual audits. |

**The weekly loop:** sense → show where it goes wrong → recommend one fix → make it → prove it with hand audits → learn for next time.

![Weekly loop](docs/images/weekly-loop.png)

Full detail: [docs/product-understanding.md](docs/product-understanding.md) and the [final report](docs/BinSight-Final-Report.pdf).

---

## Final report: findings and recommendation

The [final report](docs/BinSight-Final-Report.pdf) brings the semester's work together: problem and evidence, personas and JTBD, journey and story map, vision, metrics, PRD, prototype testing, business model and roadmap.

**What testing showed** (5 moderated 40-minute think-aloud sessions + 5 intercepts at an outdoor station):

| Measure | Target | Result | Met |
| --- | --- | --- | --- |
| Reached a logged change without help | 4 of 5 | 2 of 5 | No |
| Correct action in tasks T2–T5 | 80% | 14 of 20 (70%) | No |
| Explained sensor vs audit | 4 of 5 | 4 of 5 | Yes |
| Reliance on a result (1–5) | Median 4 | Median 4 | Yes |
| Bin users could say what is recorded | 4 of 5 | 4 of 5 | Yes |
| Install check (Grounds reviewer) | Fault fixed, no mount blocker | Fault fixed, battery swaps raised | Partly |

**Decision: MODIFY.** The evidence was trusted and read correctly; what failed was a fixable hand-off from recommendation to action, not the core idea.

**Next 90 days (from the report)**
- **Days 0–30:** approvals from Grounds, Marketing and Communications and the privacy office; re-test the Rev 2 path with 5 new participants; start Facilities and Finance interviews; ask Grounds about battery swaps.
- **Days 30–60:** baseline audits, disposal timing and a confidence survey at 2–4 stations (solar first); choose the comparison station; name the budget owner.
- **Days 60–90:** field accuracy test against the 90% gate; start the weekly review with a named owner and track Issue-to-Action Rate.

**What would change the recommendation:** fewer than 2 of 5 new participants reach any decision → stop. 4 of 5 log a change unaided → continue. Accuracy fails but teams act on manual audit data → pivot to a measurement service without hardware. No budget owner by month 6 → pivot to another buyer. Issue-to-Action below 40% on both sensor and manual findings → stop.

---

## What changed in Rev 2

These revisions come from the usability findings in Section 7.4 of the report.

| Finding in testing | Evidence | Change in this repo |
| --- | --- | --- |
| Attribution warning missed | 3 of 5 | The warning now sits **inside** the change-log form. **Log change** stays disabled until the user picks *Log with flag* or *Choose another station* ([`LogChange.dc.html`](prototype/LogChange.dc.html)). Re-tested with the 2 participants who missed it: both saw it. |
| Decisions stalled at the recommendation | 2 of 5 | Owner field beside the accept button; "Grounds is notified when you log this"; age reads "open 2 days, act within 14 days" ([`Recommendation.dc.html`](prototype/Recommendation.dc.html)). Not yet re-tested. |
| Logging after acceptance was hard to find | 2 of 5 | Labelled steps (Decide → Log → Read the result) and an **"Accept, then log this change"** button. Not yet re-tested. |
| A no-change verdict was misread | 1 of 5 (weak) | Both stations' numbers shown beside the verdict, in points ([`ResultNoChange.dc.html`](prototype/ResultNoChange.dc.html)). Not yet re-tested. |
| Install fault: a hand caught at the bag-change edge | 5 of 6 tests passed | **CAD Rev B** puts the privacy shield one notch lower; 6 of 6 tests pass ([3D CAD model](prototype/3d/BinSight-CAD-Model.html)). |
| Battery swaps may add a task for Grounds | 1 reviewer (weak) | Open question for Grounds; the pilot starts at solar-powered stations ([`HardwareModule.dc.html`](prototype/HardwareModule.dc.html)). |

---

## Hardware in 3D

Two self-contained interactive pages (three.js is bundled inside each file, so they work offline and need no install). Open them from the prototype start page or directly:

| Page | What it shows |
| --- | --- |
| [**Module CAD model**](prototype/3d/BinSight-CAD-Model.html) | CAD-style model of the clip-on module in a generic outdoor bin: iso / front / side / top / underside views, exploded 10-part assembly, dimensions, camera field of view, section cut, a realistic-materials view, and a **Rev A (as tested) vs Rev B (revised)** toggle. |
| [**Station walkthrough**](prototype/3d/BinSight-3D-Station.html) | Scroll-through of the outdoor station and the product loop: the problem, what the camera sees, one change with one owner, the before-and-after against a comparison station, the trust rules and the roadmap. |

Module concept (estimates until the hardware partner and Grounds sign off): about **160 × 100 × 50 mm plus a 20 mm shield, ~0.6 kg**, clips on in ~15 minutes with no drilling.

On the live site they are at `/3d/BinSight-CAD-Model.html` and `/3d/BinSight-3D-Station.html` once this branch is merged. Both need a browser with WebGL.

---

## Run the prototype

**Online:** https://binsightneu.netlify.app (auto-updates when `main` changes).

**Locally:** The screens are plain HTML files. Each one loads `prototype/support.js`, a small renderer, so no build step is needed.

**Option A — VS Code Live Server (easiest)**
1. Open this folder in VS Code and install the recommended **Live Server** extension when prompted.
2. Right-click `prototype/index.html` → **Open with Live Server**.

**Option B — Node**
```bash
npm start          # serves /prototype at http://localhost:5173
```

**Option C — Python**
```bash
cd prototype
python3 -m http.server 5173
# open http://localhost:5173
```

You can also double-click any `.dc.html` file to open it directly; a local server is still recommended so links behave the same as on a real site.

Start at **`prototype/index.html`** — it lists every screen.

---

## Screen map

Main navigation on Marcus's screens: **Overview · Change log · Summary**.

### Main path — from finding to proof

| # | Screen | File | Question it answers | Screenshot |
| --- | --- | --- | --- | --- |
| 1 | Overview | [`Main.dc.html`](prototype/Main.dc.html) | What needs me this week? | [view](docs/screens/01_overview.png) · [week picker](docs/screens/02_overview_picker.png) |
| 2 | Station detail (A) | [`StationDetail.dc.html`](prototype/StationDetail.dc.html) | What is going wrong here? | [view](docs/screens/03_station_a.png) |
| 3 | Recommendation | [`Recommendation.dc.html`](prototype/Recommendation.dc.html) | What should I do, and why? | [view](docs/screens/04_rec.png) · [disagree](docs/screens/05_rec_disagree.png) · [can't be done](docs/screens/06_rec_cant.png) |
| 4 | Change log | [`LogChange.dc.html`](prototype/LogChange.dc.html) | Record what I did | [form](docs/screens/07_log_form.png) · [future date error](docs/screens/08_log_error.png) · [overlap warning](docs/screens/09_log_warn.png) · [logged](docs/screens/10_log_done.png) |
| 5 | Result — improved (C) | [`ResultImproved.dc.html`](prototype/ResultImproved.dc.html) | Did my fix work? | [view](docs/screens/11_result_c.png) |
| 6 | Summary (monthly report) | [`Summary.dc.html`](prototype/Summary.dc.html) | What goes in this month's report to the University Waste Management Office team? | [view](docs/screens/12_summary.png) · [cost requested](docs/screens/13_summary_req.png) |

### When something goes wrong

| Screen | File | What it shows | Screenshot |
| --- | --- | --- | --- |
| Low confidence (B) | [`LowConfidence.dc.html`](prototype/LowConfidence.dc.html) | Sensor unsure on >15% of items → numbers hidden, no recommendation | [view](docs/screens/14_lowconf.png) · [check requested](docs/screens/15_lowconf_req.png) |
| Station offline (D) | [`Offline.dc.html`](prototype/Offline.dc.html) | "No data", never 0%; 7 days stored on the module | [view](docs/screens/16_offline.png) |
| Result — no real change (B) | [`ResultNoChange.dc.html`](prototype/ResultNoChange.dc.html) | −2% vs −4% → "no real change"; suggests a different type of fix | [view](docs/screens/17_result_b.png) |

### Off Marcus's path

| Screen | File | Who it's for | Screenshot |
| --- | --- | --- | --- |
| Install check | [`InstallCheck.dc.html`](prototype/InstallCheck.dc.html) | Installers: camera sees only the bin | [fault](docs/screens/18_install_fault.png) · [pass](docs/screens/19_install_pass.png) |
| Hardware module | [`HardwareModule.dc.html`](prototype/HardwareModule.dc.html) | Stakeholders reviewing the device | [view](docs/screens/20_hardware.png) |
| Station notice | [`StationNotice.dc.html`](prototype/StationNotice.dc.html) | People at the bin | [view](docs/screens/21_notice.png) |
| 3D module CAD | [`3d/BinSight-CAD-Model.html`](prototype/3d/BinSight-CAD-Model.html) | Stakeholders, hardware partner, Grounds | interactive |
| 3D station walkthrough | [`3d/BinSight-3D-Station.html`](prototype/3d/BinSight-3D-Station.html) | Leadership and reviewers | interactive |

A full walkthrough with notes on every state: [docs/BinSight-Prototype-Journey-Slides.pdf](docs/BinSight-Prototype-Journey-Slides.pdf).

---

## The test scenario

- **Today:** Mon Nov 23, 2026. **Latest week:** Sun Nov 15 – Sat Nov 21 (week 10 of a 15-week pilot).
- **Hand audits:** Sep 1 (baseline), Oct 1, Nov 1. **Next audit:** Tue Dec 1.

| Station | Role | Story |
| --- | --- | --- |
| **A · Curry Student Center** | Pilot (Big Belly) | Needs a decision this week |
| **B · Snell Library** | Pilot | Sign added Sep 16; sensor data quality low; no real change (−2% vs −4%) |
| **C · Centennial Walkway** | Pilot | Trash bin paired Sep 15; audits 48% → 33% → 31% vs D 45% → 44% → 43% (−35%) |
| **D · ISEC Walkway** | Comparison (unchanged) | Offline since Wed Nov 18 |

**Suggested test tasks for a session (about 15 minutes):**
1. "What needs your attention this week?" (Overview)
2. "Decide what to do at Curry Student Center." (Station detail → Recommendation)
3. "Record that the change was made today." (Change log — try a future date too, and try Station C to see the attribution warning)
4. "Did the change at Centennial Walkway work? How sure are you?" (Result)
5. "What will this month's report tell the University Waste Management Office team?" (Summary)
6. "What's happening at Snell Library and ISEC Walkway?" (edge cases)

---

## Product rules the screens follow

- **Two kinds of numbers, always labelled.** *Sensor* (dashed border) = item counts from the camera, a hint about where to look. *Audit* (solid border) = weighed by hand, the official result. Never mixed in one figure.
- **Missing data is "No data", never 0%.**
- **One recommended fix at a time**, always with its evidence (each line has a source), a runner-up and a named owner. Marcus can accept, disagree (and say why) or mark it "can't be done".
- **Fair comparison.** Results are judged against an unchanged comparison station, with a guardrail: recyclables in the trash must not go up.
- **Low trust → no advice.** If more than 15% of readings are uncertain, sensor numbers are hidden and no recommendation is made.
- **Schedule.** Weeks run Sunday–Saturday; Marcus's weekly view updates every Monday. Hand audits run on the 1st of each month.
- **Reports are monthly (for now).** One report per month, generated on the 1st and sent to the **University Waste Management Office team**. There is no weekly report.
- **Privacy.** The camera sees only inside the bin; raw images are deleted within 7 days; only item records leave the module.

---

## What the prototype tests

> *We are building this prototype to determine whether a campus recycling lead can go from a station-level contamination finding to choosing one fix and judging whether it worked, when the data shows uncertainty and gaps.*

It tests usability, trust, workflow fit and value with real stakeholders. It does **not** test sensing accuracy — that is the pilot's job.

---

## Repository structure

```
binSight/
├── README.md                         ← you are here
├── package.json                      ← `npm start` serves the prototype
├── prototype/
│   ├── index.html                    ← start page: links to all 12 screens + 3D pages
│   ├── support.js                    ← tiny renderer that makes .dc.html files run in a browser
│   ├── Main.dc.html                  ← 1  Overview
│   ├── StationDetail.dc.html         ← 2  Station detail (A)
│   ├── Recommendation.dc.html        ← 3  Recommendation
│   ├── LogChange.dc.html             ← 4  Change log
│   ├── ResultImproved.dc.html        ← 5  Result — improved (C)
│   ├── Summary.dc.html               ← 6  Monthly report
│   ├── LowConfidence.dc.html         ← E1 Low confidence (B)
│   ├── Offline.dc.html               ← E2 Offline (D)
│   ├── ResultNoChange.dc.html        ← E3 No real change (B)
│   ├── InstallCheck.dc.html          ← S1 Installer tool
│   ├── HardwareModule.dc.html        ← S2 Device
│   ├── StationNotice.dc.html         ← S3 Notice at the bin
│   └── 3d/
│       ├── BinSight-CAD-Model.html   ← interactive module CAD (Rev A / Rev B)
│       └── BinSight-3D-Station.html  ← 3D scroll-through of the station and loop
├── docs/
│   ├── BinSight-Final-Report.pdf     ← final integrated product report (Dec 9, 2026)
│   ├── product-understanding.md      ← full product write-up (current)
│   ├── BinSight-Prototype-Journey-Slides.pdf ← 23-slide walkthrough
│   ├── images/                       ← weekly loop + roadmap diagrams
│   └── screens/                      ← 21 screenshots, one per state
├── prompts/
│   └── ai-builder-prompt.md          ← prompt to rebuild this in v0 / Bolt / Lovable / React
├── tools/                            ← optional Python scripts (Playwright)
│   ├── render_screens.py             ← re-capture all screenshots
│   ├── build_slides.py               ← build the walkthrough slides HTML
│   └── slides_to_pdf.py              ← print the slides to PDF
└── .vscode/                          ← recommended extensions + Live Server root
```

---

## How the screens are built

Each `.dc.html` file is a self-contained screen: HTML markup with `{{placeholders}}`, `<sc-if>` / `<sc-for>` blocks for conditions and lists, and a small `class Component extends DCLogic` script that holds the screen's state (for example, which week is picked or whether a form was submitted). `support.js` reads that markup and renders it in the browser — no framework, no build.

To change a screen, edit its `.dc.html` file and refresh the browser.

**Re-capturing screenshots (optional):**
```bash
pip install playwright && python -m playwright install chromium
python tools/render_screens.py      # writes docs/screens/*.png
# to use an installed Chrome instead: CHROME_PATH=/path/to/chrome python tools/render_screens.py
python tools/build_slides.py        # writes tools/slides.html
python tools/slides_to_pdf.py       # writes docs/BinSight-Prototype-Journey-Slides.pdf
```

---

## Known gaps and open questions

Things to fix or decide before the Rev 2 re-test:

- **Offline screen button says "Ask Grounds to check the station."** The PRD routes hardware faults to the BinSight team, not Grounds. Decide which is right and change one of them.
- **Audit schedule conflict.** The prototype uses monthly audits on the 1st; the PRD says baseline / mid-pilot / end. A Jan 1 audit would fall in winter break. Pick one schedule and update the other.
- **Only the Overview has the newer visual style.** The other screens still use the earlier layout.
- **Not responsive.** Built for a 1280 px desktop window.
- **No real export.** "Download PDF" on the Summary is simulated.

Open product questions (see Section 10.3 of the final report):
- **Who holds the budget?** Candidates: Materials and Recycling, Grounds, the sustainability office, or dining services. No one has said they will pay.
- **Does sensing work outdoors** on hard items (clean wrap, cup with liquid, bag with trash inside)? Decided by the 90% field accuracy gate.
- **Can battery-pack swaps ride on bag changes?** Waiting on Grounds; pilot starts at solar stations.
- **Which hauler applies?** Interviews name Casella; an earlier assignment names Republic Services. Confirm before using invoices or load reports.
- **Privacy review** has not been held yet.
- How long to wait before judging a change (PRD Q-10)?
- Real module size, weight and power source (current figures are estimates).
- Should the camera pause automatically during bag changes?
- What is the real baseline contamination rate at the pilot stations?

---

## Next steps

**Product (from the final report)**
1. **Re-test the Rev 2 critical path** with 5 new participants against the same targets (4 of 5 log a change unaided). Real sensing and live data stay unbuilt until that passes.
2. **Get Grounds' answer on battery swaps** and the approvals from Grounds, Marketing and Communications and the privacy office.
3. **Name the budget owner** through Facilities and Finance interviews within 90 days.

**Prototype**
1. **Unify the look.** Bring Station detail, Recommendation, Change log, Result and Summary up to the new Overview style (tinted cards, letter badges, status pills with icons).
2. **Resolve the two conflicts above** (Offline button owner, audit schedule) so the prototype and PRD agree.
3. **Add a "back to all screens" link** on each screen for easier testing.
4. **Optional rebuild in React.** Use [`prompts/ai-builder-prompt.md`](prompts/ai-builder-prompt.md) as the spec. Keep the sample data in one file so test scenarios are easy to change.

---

## Team

EMGT 6750 Advanced Product Management, Fall 2026, Northeastern University — **Group 3:** Saisha Handoo, Shamsheer Hussain Syed, Rishabdeep Rana, Prathamesh Govilkar, Harsh Raval.

---

## Note

Sample data only. Not affiliated with or endorsed by Northeastern University.
