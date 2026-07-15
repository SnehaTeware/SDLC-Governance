# CitiusTech — SDLC Governance & Deviation Detection Tool
### Run Guide (Research Preview v1.0)

An AI-powered tool that standardizes SDLC processes: it reads a Statement of Work (SOW), classifies the project, maps it to a domain-specific SDLC model, auto-generates a governance framework (phase-wise activities, deliverables, entry/exit gates, risks and best practices), tracks actual vs expected deliverables, and flags deviations in real time with risk, root cause and recommended best practices — surfacing everything on an SQA / delivery dashboard.

---

## 1. What's in this package

| File | What it is |
|---|---|
| `sdlc-governance-prototype.html` | **The interactive tool.** Open this in a browser. |
| `Sample-SOW-Data-Modernization.md` | A sample healthcare Data Modernization SOW to test the intake flow. |
| `Data-Modernization-Estimations.csv` | Sample effort & cost estimation (opens in Excel) — the effort baseline. |
| `CitiusTech-SDLC-Governance-Walkthrough.html` | Walkthrough presentation (open in a browser; navigate with arrow keys). |
| `README-Run-Guide.md` | This document. |

---

## 2. Prerequisites

- A modern web browser (Chrome, Edge, or Firefox). **No installation, no internet** required — the tool is a single self-contained HTML file and runs fully offline.

---

## 3. How to run

1. **Open the tool.** Double-click `sdlc-governance-prototype.html` (or right-click → Open with → your browser).
2. **SOW Intake & Classify** (opens by default):
   - Three upload tiles are shown — **SOW**, **Project Plan**, **Estimation** (plan and estimation are optional enrichments). Demo files are pre-loaded.
   - Click **"⚡ Ingest all & run AI extraction"**.
3. **Review extraction.** The tool shows the extracted SOW attributes (scope, tech stack, delivery model, timeline, dependencies, success criteria) plus the schedule and effort **baselines**. Click **"🧠 Classify project type"**.
4. **Confirm the SDLC.** The **SDLC Recommendation** step shows a ranked, scored list with the best-fit model marked **★ Recommended**, plus a plain-language justification. Select a model (or keep the recommendation) and click **"✓ Confirm SDLC & generate governance"**.
5. **Governance framework** is generated — phases, mandatory deliverables, entry/exit gates, activities, risks and best practices. Click **"Create tracked project & open tracker"**.
6. **Explore** the other sections from the left navigation:
   - **Dashboard** — portfolio compliance, KPIs, market filter, project table.
   - **Project Tracker** — update deliverables, record deviation remarks, see live compliance, schedule slip and effort variance.
   - **Deviation Alerts** — the live deviation register (table) with risk, schedule slip, root cause, recommended action and remarks.

> Tip: To present the walkthrough, open `CitiusTech-SDLC-Governance-Walkthrough.html` and use the **arrow keys** (or the on-screen ‹ › buttons). Print to PDF from the browser for a shareable file.

---

## 4. Try the core loop (2 minutes)

1. Go to **Project Tracker** and select **Readmission Risk Predictor** (or **FHIR Interoperability Platform**).
2. Note the compliance banner reads **Provisional** — a high-risk **Deviation** has no remarks yet.
3. In the current phase, find the deliverable flagged **Deviation** and type a remark in the red field, then click away.
4. Watch compliance flip toward **Confirmed**, and the deviation update on the **Deviation Alerts** register.
5. Change a deliverable's status between **Delivered / On Track / Delayed / Deviation** and watch the metrics recompute live.

---

## 5. Delivery domains (SDLC models) supported

Data Modernization · Cloud Modernization · AI / ML · Application Development · Platform Build · Product Engineering. Each has its own six-phase lifecycle with domain-specific deliverables, gates, risks and best practices.

## 6. Markets

Projects are tagged to a CitiusTech market — **HHP, HMT, HLS, HPR, CT Solutions** — and the dashboard can be filtered by market.

## 7. Status model

| Status | Meaning | Deviation? | Compliance |
|---|---|---|---|
| **Delivered** | Deliverable complete | No | Counts toward compliance |
| **On Track** | In progress, on schedule | No | Not yet delivered |
| **Delayed** | Behind planned date | Yes (Medium) | Requires remarks |
| **Deviation** | Missing / non-conforming at gate | Yes (High) | Requires remarks; can block the gate |

Compliance = delivered ÷ due deliverables. It stays **Provisional** until every deviation has remarks recorded.

---

## 8. Notes & limitations (prototype)

- **Simulated intake:** the SOW/plan/estimation "uploads" are pre-loaded demo data, and the AI extraction + classification confidence are scripted to illustrate the flow. In production these come from a live document parser + model.
- **Illustrative data:** all projects, clients, dates and figures are fictional; no real patient data is represented.
- **Computed metrics are real:** deviation detection, risk levels, gate logic, compliance %, schedule-slip (working-day) math and effort-variance are live logic driven by the deliverable statuses you set. Baseline dates are generated relative to a fixed "today" (14 Jul 2026) so the demo shows a realistic mix of on-time, delayed and overdue items.
- **Data resets on reload:** the tool holds state in memory for the session; refreshing the page restores the sample data.

---

## 9. Suggested next steps for a production build

- Live document ingestion for SOW / Project Plan (MS Project, Jira, Azure DevOps) / Estimation.
- Real LLM-based extraction and classification with confidence + rationale.
- Exportable governance report (PDF/Excel), phase-gate sign-off sheets and an audit trail.
- Effort-variance deviations (auto-flag phases over the effort threshold) and trend charts.
- Role-based access for SQA vs delivery teams and integration with existing PM tooling.

---

*CitiusTech · SDLC Governance & Deviation Detection Tool · Research Preview. Illustrative content for demonstration.*
