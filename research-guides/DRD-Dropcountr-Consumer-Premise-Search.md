# Research Guide: Dropcountr Consumer & Premise Search (BizHQ+ Service Dashboard)

> Adheres to Kubra Research Guide Template (CD/1084424508). Source DRD: Confluence DROP/1895366786.

## ℹ️ About This

This research guide kicks off the UX research project for migrating the CSR (customer service rep) use cases of Dropcountr CLEAR's combined Customers/Premises screen into the BizHQ+ Service Dashboard. The guide aligns Product, Design, Engineering, and UX Research on goals, knowledge gaps, methodology, and timeline before the test plan is drafted.

---

## 🗒️ Project Details

| Field | Value |
| --- | --- |
| **Project Name:** | BizHQ+ — Service Dashboard — Dropcountr Consumer & Premise Search |
| **Date (design target):** | 2026-04-29 |
| **Epic Link:** | [DROP-2540](https://kubra.jira.com/browse/DROP-2540) |
| **Product Manager:** | @Andrew Lin |
| **Engineering Manager:** | @Peter Williams |
| **UX Designer:** | TBD |
| **UX Researcher:** | TBD |
| **Other Team Members:** | TBD |

---

## ↘️ Quick Access

| Resource | Link |
| --- | --- |
| **Design Request:** | [Airtable submission](https://airtable.com/app5mQWBY5YMb29sO/shrSUAzPd1EYUUSuE) |
| **Source DRD:** | [DRD: Dropcountr Consumer & Premise Search](https://kubra.jira.com/wiki/spaces/DROP/pages/1895366786) |
| **Related DRD (Broadcasts):** | [DRD: Dropcountr Broadcasts](https://kubra.jira.com/wiki/spaces/DROP/pages/1260552236) |
| **Current CLEAR reference:** | [dropcountr.com/clear#customers](https://dropcountr.com/clear#customers?1name=Andrew&2usage=100) |
| **Current BizHQ+ Consumers search:** | [BizHQ+ sandbox Consumers](https://abc.bizhq.kubra.io/sandbox/service/consumers/consumer) |
| **Test Plan:** | TBD |
| **FigJam Board:** | TBD |
| **Figma Prototype:** | TBD |
| **Great Question:** | TBD |
| **Test Link:** | TBD |
| **Final Deliverable:** | TBD |

---

## ⛳️ Project Goal

| Question | Details |
| --- | --- |
| **What is the purpose of this project?** | Migrate the CSR-related use cases of Dropcountr CLEAR's combined Customers + Premises screen into the BizHQ+ Service Dashboard, and resolve the duplicate-row entanglement that makes finding a specific consumer or premise slow and error-prone during inbound calls. |
| **What challenges do you hope to address?** | (1) Duplicate rows caused by the cartesian product of consumers × premises; (2) terminology drift between Dropcountr ("Customers/Premises") and BizHQ+ ("Consumers/Service Addresses"); (3) one screen serving two distinct workflows (1:1 CSR support vs. set-based broadcast audience-building); (4) ~20 filters that overload the CSR view while remaining essential to broadcasts; (5) detail-page split (one consumer detail page, one premise detail page) with cross-links. |
| **What is the desired outcome?** | A Service Dashboard search-and-detail experience that lets a water-utility employee on an inbound call find the correct consumer or premise in under 5 seconds, pivot to the relevant detail (usage, leak, irrigation, notifications) in under 200ms, and resolve common call types (high-bill, leak alert, notification prefs, move-in) without leaving the screen. |
| **Why is this research important to the business?** | Dropcountr CLEAR is being absorbed into BizHQ+ as part of platform consolidation. This is the highest-traffic CSR surface in the Dropcountr product line. A poor migration will increase average handle time, erode CSR trust, and risk regression in customer satisfaction at small/mid water utilities — the Dropcountr sweet spot. A successful migration positions BizHQ+ as a differentiated customer-360 tool in a vertical where CSR software has historically lagged the broader SaaS UX baseline. |

---

## 🌍 Market Context

> Macro framing from the design-researcher specialist. Full output retained in the appendix.

- **Dual-entity (person + premise) data models are the industry direction.** Oracle CCS, SAP IS-U/S/4HANA Utilities, and Itron Enterprise Edition have all moved to first-class Person and Premise entities, resolving the same ontological tension that the Dropcountr screen surfaces today.
- **AMI raises the bar from "time-to-find" to "time-to-insight."** With Badger BEACON, Sensus Analytics, Itron Temetra, and Aclara ACE in the field, CSRs are expected to answer usage/leak/irrigation questions in real time during a single inbound call.
- **"Magic search" is the dominant SaaS pattern** (Linear, Notion, Stripe, Salesforce Lightning, Zendesk, Front, Intercom). Utility CSR tools have lagged this pattern — making it a genuine differentiator if executed well, and a credibility trap if executed poorly.
- **Small/mid utility staff are multi-hat.** The same employee runs broadcasts AND handles phone support, which means the screen must serve two activity systems without contaminating either.
- **Terminology standardization on "Consumer / Service Address"** aligns with regulator (PUC, AWWA) reporting language and with the broader BizHQ+ platform.

**Closest comparables:** Salesforce Service Cloud (Person Account model, grouped global search), Zendesk Support (User + Organization, cross-linked w/ type chips), HubSpot (Contacts ↔ Companies many-to-many), and Kubra's own internal payables ↔ consumers cross-linked pattern.

**Recommended framework:** **Jobs-to-be-Done** as primary lens ("What is the CSR hiring this screen to do during a 90-second call?"), with **Activity Theory** as a complement for modeling the CSR vs. Broadcasts activity-system contradictions, and **Double Diamond** as the process scaffold.

---

## 🧐 Knowledge Gap Activity

| What We Know | What We Think We Know | What We Don't Know |
| --- | --- | --- |
| Dropcountr CLEAR's Customers screen entangles Customers + Premises, producing duplicate rows. | CSRs probably use only 1–2 of the ~20 filters during inbound calls; the rest are broadcast-only. | The actual call-shape distribution: what fraction of calls open with a name vs. a partial address vs. a phone number vs. an account #. |
| The same screen is used for both CSR 1:1 support and broadcast audience-building. | The "magic search" pattern is faster than tabbed filters, but it depends on ranking quality. | How often CSRs today pick the wrong row from the entangled list, and what the downstream cost is (wrong usage read aloud, misrouted leak alert). |
| BizHQ+ already has a cross-linked search pattern (payables ↔ consumers). | CSRs will resist a terminology shift from "Customers/Premises" to "Consumers/Service Addresses" without in-product affordances. | Whether CSRs, utility managers, and end-residents use Customer/Consumer/Premise interchangeably or with distinct meanings. |
| BizHQ+ target terminology is "Consumer" and "Service Address" (regulator-aligned). | Detail-page split (Consumer detail + Premise detail) maps to BizHQ+'s existing pattern (payables detail + consumer detail). | What share of records actually have 1-to-many relationships (snowbirds, landlords, commercial portfolios, shared households). |
| Detail pages must surface: notes, contact info, linked entities, usage graphs, leak/irrigation, notifications, impersonation. | Magic-search ranking failures cause permanent trust loss in stressful CSR contexts. | Pivot patterns after the CSR finds the right record — what tab do they go to first, second, third? |
| Impersonation into Dropcountr HOME is required for resolving consumer-facing UX issues. | Headset-bound, keyboard-first CSRs benefit disproportionately from keyboard scope toggles. | The cross-workflow contamination cost when the same employee toggles between Broadcasts and CSR support in one session. |
| Sub-5-second comprehension and sub-200ms pivot are the implicit performance bars under call-time pressure. | Cross-link integrity (orphaned premises, merged consumers) is at risk without explicit guardrails. | The training overhead of migrating existing Dropcountr CLEAR utilities to BizHQ+ terminology. |
| | | Call-center ergonomics: headset use, dual monitors, screen-reader / magnification needs across the Dropcountr customer base. |

---

## ✏️ Key Research Questions

1. **Call-shape distribution:** What is the actual distribution of opening tokens CSRs receive in the first 15 seconds of a call (name, partial address, phone, account #, descriptive reference like "my neighbor's house"), and how does that distribution differ by utility size and region?
2. **Mental model:** When a CSR hears "customer," what entity do they reach for first — the person, the address, or the account? How does this differ from how callers use the same word?
3. **Disambiguation behavior:** When confronted with multiple matching rows, what differentiators do CSRs use to pick the right one, in what order, and how often do they pick wrong or defer the decision back to the caller?
4. **Magic vs. dual search under load:** Under realistic call conditions, does a single unified search outperform paired Consumer/Premise searches on time-to-correct-record, error rate, and self-reported confidence — and does that result hold under degraded inputs (typos, partial data, ambiguous callers)?
5. **Filter usage:** Which of the ~20 broadcast filters do CSRs actually invoke during inbound calls, and which create more visual noise than value?
6. **Pivot patterns:** After landing on the correct record, what is the most frequent next destination (usage, leak, billing, notifications, household details), and what proportion of calls require pivoting between two or more detail tabs?
7. **Telemetry comprehension:** Within 5 seconds of opening a consumer/premise detail view, can the CSR accurately verbalize the most caller-relevant status (active leak, irrigation overrun, normal usage) without scrolling or hovering?
8. **Terminology transition cost:** What is the muscle-memory and onboarding cost of replacing "Customers/Premises" with "Consumers/Service Addresses," and does it differ by tenure, utility size, or CIS backend?

---

## 🧠 UX Insights (Frictions & Cognitive Hotspots)

> End-user lens from the ux-researcher specialist. Full output retained in the appendix.

### Primary frictions

- **Psychological:** call-time tunneling; disambiguation guilt / wrong-row fear; terminology dissonance between caller language and system language; magic-search trust collapse on first bad ranking; cross-workflow context-switch fatigue.
- **Physical:** headset-bound, keyboard-first ergonomics; dual-monitor split attention; caller-driven input pacing (the CSR cannot pause the caller to think); noisy small-office environments.
- **Digital:** duplicate rows as cognitive landmines; ~20-filter overhead for the wrong job; result-list ambiguity between person fields and premise fields; pivot latency above 200ms; privacy leakage at the result-list level.

### Cognitive-load hotspots

| Step | Hotspot | Mitigation lever |
| --- | --- | --- |
| (a) Typing the search | Ambiguity of what is supported — placeholder must telegraph multi-entity scope | Affordant placeholder, recent searches, type-ahead suggestions grouped by entity |
| (b) Interpreting results | Entity-type confusion (chunking failure) | Gestalt grouping, entity icons, type chips, distinct typographic treatments, match-highlighting |
| (c) Disambiguating duplicates | Highest-load moment in the flow | Inline differentiators per row (masked phone last-4, premise count, status chip) — never force a row-open to compare |
| (d) Pivoting to detail | Loss of search context on click | Peek panel or split view; preserve query in URL/state; speculative prefetch on hover |
| (e) Reading telemetry | Data-ink overload, anchoring bias | Progressive disclosure: headline status → sparkline → drill-down; plain-language status badges |

### Heuristic synthesis

The strongest position is **hybrid, not binary**: a single magic-search input *with visible entity-typed result groups* and a *keyboard-accessible scope toggle* (`/person`, `/address`). This preserves the speed and SaaS-pattern familiarity of magic search while letting power users scope when they want to. The decision should not be made on preference data; it must be made on observed time-to-correct-record and error rate under realistic call conditions.

---

## 🧩 Service Blueprint & Ecosystem

> Systemic lens from the service-designer specialist. Full output retained in the appendix.

### CSR-on-inbound-call blueprint (compressed)

| Phase | Frontstage UI | Backstage system | SLO |
| --- | --- | --- | --- |
| A. Identification (0–15s) | Persistent global search; multi-entity placeholder; keyboard scope hints | Search-gateway fan-out across consumer + premise + CIS + meter indexes | First result paint p95 < 400ms |
| B. Disambiguation (15–45s) | Entity-grouped results; inline differentiators; duplicate warnings | Differentiator-enrichment service; duplicate-cluster precomputation; match-confidence scoring | Wrong-row selection rate < 2% in usability tests |
| C. Pivot to detail (45–60s) | Peek panel or split view; preserved query; cross-link chips | Single detail-aggregation API (parallel fan-out); speculative prefetch on hover | Pivot paint p95 < 200ms |
| D. Issue resolution (60s–5min) | Progressive-disclosure telemetry cards; action rail (impersonate, notify, dispatch) | AMI read-through; leak detection; notification engine; impersonation SSO token | Headline status comprehended < 5s |
| E. Wrap-up (5min+) | Disposition log; dual-association case attached to both Consumer and Premise | Audit-log pipeline on separate write path | Audit lag < 30s |

### Ecosystem

The Service Dashboard sits inside the BizHQ+ Shell alongside Broadcasts, Payables, and the existing Consumers screen, all sharing a **unified multi-entity search index**, a **shared filter library**, and the canonical **Consumer / Premise entity services**. It integrates outward to per-CIS adapters (Tyler Munis, Cayenta, Harris NorthStar, Oracle CC&B, CUSI), to AMI providers (Itron, Badger, Sensus, Neptune, Aclara), and to Dropcountr HOME via short-lived impersonation tokens.

### Operational bottlenecks to watch

1. Search-index freshness lag from CIS writes (target: sub-30s).
2. Cross-system fan-out latency on detail pivot (mitigate via parallel aggregation API + hover prefetch).
3. CIS adapter variability across backends (graceful degradation required).
4. AMI provider rate limits (tiered caching, nightly pre-aggregation).
5. Duplicate-cluster compute at query time (precompute offline; flag at index time).

### Cross-workflow alignment (CSR vs. Broadcasts)

Architectural answer: **shared services, separated experiences.** Same filter library, same search index, same entity services — but workflow-specific entry intents (find one fast vs. find many), default states, saved-view registries, and telemetry tags.

### Data integrity guardrails

- Effective-dated consumer ↔ premise link table (owner / tenant / billing-only); never hard-delete.
- Orphaned premises remain discoverable with "Vacant" status; reconciliation job for stale links.
- Consumer merges emit redirect records; splits require supervisor approval.
- Privacy: masked PII pre-selection, full PII post-selection with audit log; tenant/landlord view separation by caller role.
- Single glossary service exposes canonical terms with locale/tenant overrides — no hardcoded labels.

---

## 🗓️ Recruitment Criteria

**Total: 18–24 unique participants across phases, with re-recruitment permitted in Phases 2–3.**

| Dimension | Distribution |
| --- | --- |
| **Role mix** | CSRs / frontline phone support: 12–14 · Multi-hat operators (broadcasts + CSR): 4–5 · CSR supervisors / billing leads: 2–3 · Field/meter techs (light-touch): 1–2 |
| **Utility size** | Small (<10k connections): 30% · Mid (10k–50k): 50% · Large (50k+): 20% |
| **AMI experience** | Active AMI users: 70% · AMR or hybrid: 20% · Manual-read only: 10% |
| **Tenure** | <1 year: 25% · 1–5 years: 50% · 5+ years: 25% |
| **Geography / regulation** | Mix of CA, TX, FL, Midwest, Northeast (regulatory variance) |
| **CIS backend** | Mix across Tyler Munis, Cayenta, Harris NorthStar, Oracle CC&B, CUSI |
| **Accessibility** | At least 2 CSRs using screen readers or magnification |
| **Exclusion** | Prior involvement in BizHQ+ design work |

---

## 🔬 Recommended Methodology

NN/g-grade, mixed-methods, sequenced from generative to evaluative.

### Phase 1 — Generative & Diagnostic (Weeks 1–3)

| Method | Purpose | Gaps addressed |
| --- | --- | --- |
| **Contextual Inquiry** — on-site, 6–8 CSRs across 4–6 utilities | Observe live or recorded inbound calls; capture call-shape, pivot patterns, workarounds, ergonomics | Call-shape, pivot patterns, ergonomics, cross-workflow contamination |
| **Telemetry / log analysis** of existing CLEAR product | Quantify filter usage, search-token patterns, duplicate-pick reversals, time-to-detail | Filter usage, multi-premise prevalence, duplicate cost |
| **Semi-structured interviews** (45 min, same participants) | Surface mental models for Customer/Consumer/Premise; emotional jobs (confidence, blamelessness) | Mental model, terminology cost |
| **Card sort** (hybrid open + closed, 12–15 participants via UserZoom / Optimal Workshop) | Validate terminology and result-detail field grouping | Mental model, terminology cost |

### Phase 2 — Formative Evaluation (Weeks 4–6)

| Method | Purpose | Gaps addressed |
| --- | --- | --- |
| **Tree test** (Treejack, ~30 participants, remote unmoderated) | Validate findability under both magic and dual IAs | Mental model, pivot patterns |
| **Moderated comparative usability test** (within-subjects, 8–10 CSRs, magic vs. dual) | Direct comparison on realistic call scenarios; SUS, SEQ, time-on-task, error rate, trust signals | Disambiguation cost, credibility trap |
| **Heuristic evaluation** (3 evaluators, NN/g 10 + utility-specific heuristics) | Independent expert review of both prototypes, scored on severity | All proposed-design risks |

### Phase 3 — Iterative Refinement (Weeks 7–9)

| Method | Purpose | Gaps addressed |
| --- | --- | --- |
| **RITE** — 2–3 cycles of 4–5 CSRs | Fix-test-fix on the winning direction | All residual usability issues |
| **Diary study** — 1 week, 6 CSRs, daily structured prompt | Longitudinal behavior: workflow contamination, terminology adoption curve, edge-case calls | Cross-workflow contamination, terminology, long-tail call shapes |

**Deprioritized:** A/B testing in production (slow to read; high-stakes), preference testing alone (unreliable), large-N surveys (low signal for behavioral specifics).

---

## 📣 Communication Cadence

- **Where:** Slack channel (TBD — propose `#bizhq-service-dashboard-research`)
- **Cadence:** Weekly updates to PM/EM/Design during Phase 1–2; share updates as new information is available during Phase 3 RITE cycles.
- **Stakeholders:** Andrew Lin (PM), Peter Williams (EM), UX Designer (TBD), UX Researcher (TBD).

---

## ⏳ Timeline

> To be finalized once the UX Researcher drafts the Test Plan. Stakeholders have **3 days** to review the timeline and test plan after drafting. Reference: [UX Research process scope](https://kubra.jira.com/wiki/spaces/CD/pages/1087701422).

| Task Summary | Projected Timeline | Status | Jira Ticket |
| --- | --- | --- | --- |
| **Test Plan Creation and Review** | TBD | Not started | TBD |
| **Study Creation** | TBD | Not started | TBD |
| **Internal Study Review** | TBD | Not started | TBD |
| **Publish / Conduct Phase 1 (Contextual Inquiry + Interviews + Card Sort)** | TBD | Not started | TBD |
| **Publish / Conduct Phase 2 (Tree Test + Comparative Usability + Heuristic Eval)** | TBD | Not started | TBD |
| **Publish / Conduct Phase 3 (RITE + Diary Study)** | TBD | Not started | TBD |
| **Analyze Study Results** | TBD | Not started | TBD |
| **Deliverable Creation** | TBD | Not started | TBD |
| **Final Deliverable Hand-Off** | Target: 2026-04-29 (design target) | Not started | TBD |

---

## ❓ Open Questions

Carried forward from the source DRD and surfaced by the research chain:

1. **Terminology:** Stick with Dropcountr's "Customers / Premises" or shift to BizHQ+'s "Consumers / Service Addresses"? (Source DRD open question — to be answered by card sort + interviews.)
2. **Search architecture:** One unified "magic search" (account-payables pattern) vs. multiple cross-linked searches (payables↔consumers pattern)? (Source DRD open question — to be answered by comparative usability test. Working hypothesis: hybrid magic search with visible entity groups + keyboard scope toggle.)
3. **Filter set scope:** How aggressively should the CSR view hide or deprioritize the ~20 broadcast filters? Should filter availability be role-aware or task-aware?
4. **Privacy / tenant-landlord separation:** What is the caller-role capture model at call open? Does the CSR self-declare, or does the system infer?
5. **Per-tenant terminology overrides:** Should the glossary service support utility-specific terminology (e.g., "ratepayer," "account holder," "occupant")?
6. **CIS adapter coverage:** Which CIS backends are in scope for v1? Performance budgets per adapter?
7. **Impersonation governance:** Read-only by default? Audit-log retention requirements per state regulator?

---

## ✅ To-do

- [ ] Assign UX Researcher and UX Designer.
- [ ] Confirm Slack channel and communication cadence with @Andrew Lin and @Peter Williams.
- [ ] Pull CLEAR telemetry: filter usage, search-token patterns, time-to-detail, duplicate-pick reversals.
- [ ] Identify 4–6 utilities for contextual inquiry; coordinate with CSM team.
- [ ] Schedule kickoff with PM, EM, Design, Research.
- [ ] Draft Test Plan from this research guide.
- [ ] Confirm legal/compliance review path for water-usage privacy and impersonation audit.
- [ ] Align with Broadcasts DRD owner on shared filter library contract.

---

## 📑 Documentation

| Date | Meeting | Summary |
| --- | --- | --- |
| TBD | Kickoff (TBD) | TBD |

---

# Other Resources

## 🖼️ Sample Images

See the source DRD for current CLEAR Customers + Premise search screens, current CLEAR user + premise details page, and current BizHQ+ Consumers search reference: [DRD on Confluence](https://kubra.jira.com/wiki/spaces/DROP/pages/1895366786).

---

## Appendix A — Chain Execution Log

| Step | Specialist | Contribution |
| --- | --- | --- |
| 1 | **design-researcher** | Macro market trends, dual-entity person+premise data model, competitive landscape (Oracle CCS, SAP IS-U, WaterSmart, Salesforce, Zendesk, HubSpot, Kubra payables↔consumers), framework recommendation (JTBD primary, Activity Theory secondary), knowledge gaps, strategic risks. |
| 2 | **ux-researcher** | Psychological/physical/digital frictions, cognitive-load hotspots per flow step, NN/g-grade methodology in three phases, recruitment profile (18–24 participants), 8 pre-drafted research questions, heuristic severity scoring for magic-vs-dual decision, hybrid recommendation. |
| 3 | **service-designer** | Five-phase frontstage/backstage blueprint, ecosystem map (BizHQ+ Shell + shared services + CIS/AMI integration), operational bottlenecks ranked by SLO impact, cross-workflow architectural separation, data integrity guardrails, PM/UX/Eng implementation recommendations and seed user stories. |
| 4 | **Lead (synthesis)** | Combined the three layers into this Research Guide adhering to the Kubra Research Guide Template (CD/1084424508). |
