# CodeAtlas Business Plan

|                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document**                    | Business Plan                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Version**                     | 1.0                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Date**                        | 28 November 2026                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Owner**                       | Founder (Amit)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Status**                      | Draft for founder approval                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Repository state at writing** | `main` at `0099c46`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Related documents**           | [01 Strategy](../strategy-and-delivery/01_COMPANY_AND_PRODUCT_STRATEGY.md), [02 PRD](../strategy-and-delivery/02_PRODUCT_REQUIREMENTS_DOCUMENT_PRD.md), [03 TDD](../strategy-and-delivery/03_TECHNICAL_DESIGN_DOCUMENT_TDD.md), [11 Pricing](../strategy-and-delivery/11_PRICING_AND_PACKAGING.md), [12 Sales](../strategy-and-delivery/12_SALES_CUSTOMER_DISCOVERY_PLAYBOOK.md), [16 Financial model](../strategy-and-delivery/16_FINANCIAL_MODEL_ASSUMPTIONS.md), [Expansion Plan](EXPANSION_PLAN.md), [Production Readiness Feature Plan](PRODUCTION_READINESS_FEATURE_PLAN.md) |

> **How to read this plan.** Every price, volume and cost figure in this plan is a **hypothesis** taken from the strategy package and the financial scenario model. None of them is a forecast, a measured market figure or a customer commitment. CodeAtlas has **no paying customers yet**. Facts about the product are labelled with the evidence behind them. This plan brings the existing strategy package (documents 00 to 23) together into one place, and records the decisions the founder approved between 14 and 16 November 2026. Where this plan and the package differ, the package and any accepted ADR take precedence ([ADR 0024](../../documentation/architecture/adr/0024-strategy-package-is-the-product-baseline.md)).

---

## 1. Executive summary

**CodeAtlas is local-first software architecture intelligence.** It analyses an existing repository on the customer's own machine. It maps modules, dependencies, HTTP routes, database tables and change impact, and labels every relationship as **observed**, **inferred** or **unknown**, with file-and-line evidence. Coverage and gaps are shown explicitly rather than hidden.

**The problem.** Consultancies and engineering teams regularly inherit systems they did not build. Discovering how those systems work is slow, manual, senior-engineer work. Clients often forbid uploading their source code to a third-party SaaS service, which rules out many hosted tools.

**The entry offer.** A fixed-scope, paid **Architecture Intelligence Assessment** of one repository. The customer runs CodeAtlas in its own environment, and receives an executive and technical report plus a findings workshop. The test prices are ₹1.5–3 lakh in India and USD 5,000–7,500 internationally.

**Who it is for first.** Boutique and mid-sized modernisation consultancies and software engineering firms (roughly 30–500 engineers) in India and internationally. These firms repeatedly assess unfamiliar client codebases under confidentiality constraints.

**How the business grows.** Assessments → a **Professional** software licence for repeat analysis and reports → **Enterprise** contracts for governance, private deployment and CI integration. The analysis engine is open source (Apache-2.0). Report generation and Pro/Enterprise features are proprietary and paid (open-core, [ADR 0030](../../documentation/architecture/adr/0030-open-core-boundary.md)).

**Where the business stands (28 Nov 2026).** The engine is substantially built and tested: 784 automated tests pass, dependency audit is clean, and CI is green. It has TypeScript/PostgreSQL and Java/Spring route, table, dependency-injection, flow and module analysis. It has a network-denied CI check, SBOM, third-party notices, an installable Linux archive, a customer runbook and a client pitch deck. The **paid report generator, contract papers, a signed release and the first pilot do not exist yet** ([Production Readiness Feature Plan](PRODUCTION_READINESS_FEATURE_PLAN.md)).

**The 90-day objective.** Deliver one to three paid design-partner assessments. Measure delivery hours, the findings clients used, and the corrections they needed. Learn whether clients want continued software use.

---

## 2. Company

| Item         | Position                                                                                                                                                                                     |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Working name | CodeAtlas (product). ArchLens is the Claude Code skill that bundles the CodeAtlas indexer. Both names are pending trademark clearance ([legal review](../legal/LEGAL_REVIEW.md), risk LG-02) |
| Founder      | Amit (founder-led; engineering executed with Claude Code, with founder approval of scope, customer commitments and security posture)                                                         |
| Legal entity | **To be confirmed.** An entity, GST registration and founder IP assignment are needed before the first invoice ([doc 17](../strategy-and-delivery/17_LEGAL_IP_AND_GOVERNANCE_CHECKLIST.md))  |
| Licensing    | Open-core: engine under Apache-2.0 (public repository); paid report generator and Pro features in a separate private module                                                                  |
| Ambition     | A globally scalable software company, validated first through paid services-led assessments                                                                                                  |

### Mission

Help teams understand complex software before they change it, with evidence they can check and honest limits they can trust.

### Principles that shape the business

1. **Evidence over confident guesses.** "Unknown" is a valid result, and coverage gaps are always disclosed.
2. **Customer controls the code.** Core analysis runs offline on the customer's machine, and AI is optional.
3. **No claim without proof.** Accuracy, performance and compliance claims are published only after measurement ([doc 14 claims policy](../strategy-and-delivery/14_MARKETING_WEBSITE_AND_PRODUCT_PITCH.md)).
4. **Services are a discovery tool, not the destination.** Assessments fund learning, and the goal is recurring software revenue.

---

## 3. Problem and opportunity

### 3.1 The problem

- Documentation for inherited systems is incomplete, stale or absent.
- Dependencies cross layers (UI → API → service → database → configuration) that no single tool shows end to end.
- Discovery consumes the most expensive people on a modernisation engagement, before any billable delivery starts.
- AI coding assistants can explain code, but they rarely state what they could not see, and confident but incomplete answers are risky during modernisation planning.
- Client confidentiality often prohibits uploading source code to a hosted service.

### 3.2 Why now

- Software estates are changing faster, and AI-assisted development increases change velocity, so knowing what a change touches matters more.
- Modernisation and legacy-transformation work remains a sustained services market. The size of the segment CodeAtlas can reach must be built bottom-up from named accounts ([doc 15](../strategy-and-delivery/15_INVESTOR_STRATEGY_AND_PITCH_NARRATIVE.md)). **No TAM figure is claimed in this plan.**
- Security and data-residency expectations (India DPDP Act, GDPR) favour tools that keep code inside the client's environment.

### 3.3 Market sizing method (to be completed with discovery data)

| Step | Method                                                                   | Status                |
| ---- | ------------------------------------------------------------------------ | --------------------- |
| 1    | Build a named list of 100 target consultancies (India and international) | Not started           |
| 2    | Estimate assessments each could buy per year from discovery calls        | Not started           |
| 3    | Multiply by validated price per assessment                               | Prices are hypotheses |
| 4    | Add Professional/Enterprise potential only after repeat-use evidence     | Not started           |

---

## 4. Product

### 4.1 What exists today (verified 28 Nov 2026 unless marked)

| Capability                                                                                                                            | State                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Local indexing with evidence classes (observed / inferred / unknown) and file:line provenance                                         | Built and tested                                                                                  |
| HTTP routes: NestJS, Spring MVC, JAX-RS, Next.js, Express                                                                             | Built and tested; measured on Immich, Spring PetClinic, JHipster sample, Keycloak                 |
| Database: SQL schemas, migrations replayed in order, ORM/query-builder → table links (Kysely, JPA, Prisma, TypeORM, Drizzle and more) | Built and tested                                                                                  |
| Java/Spring: bean wiring, controller → service → repository flows, Maven/Gradle modules                                               | Built and tested                                                                                  |
| Change-impact analysis carrying the weakest evidence class                                                                            | Built and tested                                                                                  |
| Coverage, exclusions (`--exclude`), unresolved findings by kind                                                                       | Built and tested                                                                                  |
| Versioned assessment data model (`assessment.json`)                                                                                   | Built and tested                                                                                  |
| Offline architecture map (`brain.html`) and web UI                                                                                    | Built and tested                                                                                  |
| Network-denied CI check, SBOM, third-party notices, hostile-repository tests, redacted support bundle                                 | Built; in CI                                                                                      |
| Installable Linux x64 archive with bundled Node.js runtime                                                                            | Built in CI; **not released or signed**. macOS untested; Windows unsupported                      |
| Customer-operated assessment runbook                                                                                                  | Written and rehearsed                                                                             |
| **Client-ready report (HTML/PDF)**                                                                                                    | **Not built** (paid module, waiting on a private repository)                                      |
| Accuracy figures                                                                                                                      | Measured by Claude-made labels; **not yet human spot-checked**, so they are for internal use only |
| Real AI model quality                                                                                                                 | **Not evaluated**                                                                                 |

### 4.2 Product stages

| Stage           | Offer                                            | What the customer gets                                                                                               | Revenue type                                                           |
| --------------- | ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| 1. Assessment   | Fixed-scope Architecture Intelligence Assessment | Locally run analysis, executive and technical report, evidence appendix, coverage and limitations, findings workshop | Project fee                                                            |
| 2. Professional | Software licence for teams that want repeat use  | Report generation, saved projects, repeat runs and baseline comparison, advanced impact, professional support        | Subscription (unit to be validated: seat, workstation or organisation) |
| 3. Enterprise   | Annual contract                                  | Multi-user and RBAC, audit, policy controls, private cloud/on-prem packaging, CI drift checks, SSO                   | Annual licence + scoped services                                       |

The free **Community** edition (open-source engine) is the top of the funnel and the credibility layer. It is not a revenue line.

---

## 5. Target customers

### 5.1 Ideal customer profile (initial)

- Boutique and mid-sized modernisation consultancies and software engineering firms, roughly 30–500 engineers (a guideline, not an exclusion).
- They repeatedly inherit or assess client repositories (modernisation, migration, maintenance takeover, technical due diligence).
- Their clients restrict source-code upload.
- They can approve a bounded pilot without long enterprise procurement.
- Their stack fit is TypeScript/Node + PostgreSQL (first) or Java/Spring (second).

### 5.2 Buyers and users

| Role                          | Interest                                                           |
| ----------------------------- | ------------------------------------------------------------------ |
| Founder / CEO / delivery head | Faster, more defensible discovery; repeatable deliverable; margin  |
| CTO / modernisation director  | Architecture baseline, risk and impact before committing to a plan |
| Senior engineer / architect   | Navigation, evidence, impact of a specific change                  |
| End client's security team    | Assurance that code stays inside their environment                 |

### 5.3 Geography

India and international markets in parallel (founder decision, 15 Nov 2026). India offers proximity and faster founder-led sales. International (US, UK, Europe, Australia) offers higher price points. See the [Expansion Plan](EXPANSION_PLAN.md).

---

## 6. Competition and differentiation

Competitor facts below were checked on 14 November 2026 and must be re-checked before external use.

| Competitor                               | Position (as checked)                                                                               | How CodeAtlas differs                                                                                      |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| GitNexus                                 | Closest product: code graph with MCP tools including impact; PolyForm Noncommercial licence         | Commercial-friendly licence for the engine; evidence classes on every edge; assessment workflow and report |
| Sourcegraph                              | Ending Cody (31 Jan 2027); selling code graph and MCP to agents; Enterprise from about USD 16K/year | Local-first, single-repository assessment at a project price, without a platform rollout                   |
| Swimm                                    | Pivoted to agentic modernisation, with on-prem and MCP                                              | Explicit observed/inferred/unknown semantics and coverage disclosure                                       |
| CAST Imaging                             | Established enterprise architecture analysis, with MCP                                              | Lighter, faster to start, priced for boutique consultancies                                                |
| SciTools Understand                      | Desktop static analysis at about USD 100–120 per seat per month                                     | Cross-layer route → service → table view and a consultancy-ready deliverable                               |
| Claude Code / Cursor / native assistants | General AI coding help                                                                              | Deterministic, reproducible, evidence-labelled inventory, plus a report a client can sign off              |

**Differentiation thesis.** CodeAtlas does not claim local execution alone is unique ([doc 01 §5](../strategy-and-delivery/01_COMPANY_AND_PRODUCT_STRATEGY.md)). The intended advantage is the combination of five things:

1. Transparent evidence labels.
2. File-and-line provenance.
3. Explicit coverage and unresolved findings.
4. Cross-layer mapping.
5. A repeatable consultancy deliverable backed by published, stack-specific benchmarks.

---

## 7. Business model and pricing

### 7.1 Assessment packages (test prices, doc 11)

| Package   |      India | International | Scope                                                                           |
| --------- | ---------: | ------------: | ------------------------------------------------------------------------------- |
| Discovery |  ₹1.5 lakh |     USD 5,000 | One bounded repository: inventory, architecture overview, coverage and findings |
| Standard  | ₹2.25 lakh |     USD 6,000 | Discovery plus dependency, API/database findings and impact walkthrough         |
| Complex   |   ₹3 lakh+ |    USD 7,500+ | Larger or multi-module scope, deeper framework review, workshop                 |

**First pilots.** The first design-partner pilot(s) are offered at a disclosed discount in exchange for structured feedback and, where the client agrees in writing, a reference. The discount is traded for scope and permissions, never given silently ([doc 13](../strategy-and-delivery/13_NEGOTIATION_AND_PROCUREMENT_PLAYBOOK.md)).

### 7.2 Software tiers

| Tier                           | Price                                                               | Status                                                          |
| ------------------------------ | ------------------------------------------------------------------- | --------------------------------------------------------------- |
| Community (open-source engine) | Free                                                                | Available from source                                           |
| Professional                   | Placeholder ₹25,000 per month in the scenario model; unit undecided | Price only after repeat-use evidence                            |
| Enterprise                     | Annual, scoped                                                      | No published price until discovery and cost-to-serve data exist |

### 7.3 Commercial rules

- Price by scope after a scoping call, not by lines of code.
- No unlimited repositories or consulting in entry plans.
- Quote currency, taxes, payment terms (for example 50% at kickoff, 50% on delivery) and validity.
- Charge separately for unsupported stacks, custom integrations and custom deployment.

---

## 8. Go-to-market

### 8.1 Motion

Founder-led, outbound and relationship-based sales to consultancies, run in India and internationally in parallel.

### 8.2 Funnel hypothesis (doc 12, planning assumption only)

100 named target accounts → 30 meaningful conversations → 10 qualified → 5 scoped proposals → 1–3 paid pilots.

### 8.3 Sales assets

| Asset                                                        | State                                                          |
| ------------------------------------------------------------ | -------------------------------------------------------------- |
| Client pitch deck, presenter script, design guide            | Done (v1, 22 Nov 2026); not yet tested in PowerPoint           |
| Demo on public repositories (Immich, Spring PetClinic)       | Possible today                                                 |
| Sample assessment report                                     | **Missing**: needed before demos (roadmap gate G1)             |
| Capability sheets (TS/PostgreSQL, Java/Spring)               | Drafted; **awaiting founder approval**                         |
| SOW template                                                 | Template only; needs legal review                              |
| NDA, MSA, data-processing terms                              | **Missing**                                                    |
| Website                                                      | Not started; blocked on trademark clearance before brand spend |
| Procurement / security pack (data-flow sheet, SBOM, notices) | Largely available from the repository                          |

### 8.4 Delivery model

1. Scoping call → written scope and exclusions → SOW signed.
2. Client engineer installs CodeAtlas and runs it with the network off, following the [customer runbook](../../documentation/operations/CUSTOMER_ASSESSMENT_RUNBOOK.md). The founder joins by screen share where allowed.
3. The client reviews the outputs and shares only what it approves.
4. The provider prepares the report and runs the findings workshop.
5. Corrections are handled within the agreed window, and a feedback interview follows.

AI enrichment stays **off** for client runs unless the SOW explicitly approves a model (legal operating rule, 15 Nov 2026).

---

## 9. Operations plan

| Area              | Plan                                                                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Engineering       | Founder plus Claude Code, sprint by sprint, under the repository's governance (CLAUDE.md, Definition of Done)                                          |
| Delivery          | Founder-delivered for the first 3–5 assessments, measuring hours per assessment                                                                        |
| Support           | Email support with defined severity levels and response times (to be written before list-price sales)                                                  |
| Security          | Threat model, egress testing, SBOM, private vulnerability reporting via GitHub; external review before Enterprise                                      |
| Legal and finance | External lawyer for NDA/MSA/SOW/DPA and the paid-module licence; chartered accountant for GST, export-of-services and withholding tax                  |
| Cadence           | Weekly founder review (pipeline, delivery hours, corrections, cash) per [doc 18](../strategy-and-delivery/18_METRICS_AND_FOUNDER_OPERATING_CADENCE.md) |

---

## 10. Financial plan

### 10.1 Scenario model (monthly steady state, from `CodeAtlas_Financial_Scenario_Model.xlsx`)

These figures come straight from the model's editable hypotheses: an India price of ₹2,25,000, a global price of USD 6,000 at ₹88 per USD, a Professional licence at ₹25,000 per month, fixed costs of ₹5,00,000 per month, and delivery costs of ₹70,000 per India and USD 1,800 per global assessment. **They are illustrations of the model's logic, not a forecast.**

| Scenario | India / mo | Global / mo | Pro customers | Revenue (₹/mo) | Variable cost (₹/mo) | Fixed cost (₹/mo) | Operating contribution (₹/mo) |
| -------- | ---------: | ----------: | ------------: | -------------: | -------------------: | ----------------: | ----------------------------: |
| Downside |          1 |           0 |             0 |       2,25,000 |               70,000 |          5,00,000 |                     −3,45,000 |
| Base     |          2 |           1 |             5 |      11,03,000 |             2,98,400 |          5,00,000 |                      3,04,600 |
| Upside   |          4 |           2 |            15 |      23,31,000 |             5,96,800 |          5,00,000 |                     12,34,200 |

**Reading.** At the model's placeholder fixed cost, about two India assessments and one international assessment per month, with modest Professional uptake, cover costs. One assessment a month does not. The fixed cost of ₹5 lakh per month is a placeholder. It must be replaced with actual founder pay, tools, legal and travel costs.

### 10.2 Start-up costs to budget (amounts unknown until quoted)

| Item                                            | Needed for              | Notes                            |
| ----------------------------------------------- | ----------------------- | -------------------------------- |
| Company formation, GST, accountant              | First invoice           | Quote required                   |
| Lawyer: NDA, MSA, SOW, DPA, paid-module licence | First paid pilot        | Quote required                   |
| Trademark search and filing                     | Website and brand spend | Quote required                   |
| Code-signing certificate(s)                     | Signed release          | Free options to be checked first |
| Domain, email, website hosting                  | Website                 | Small annual cost                |
| External security review                        | Enterprise sales        | Later                            |

No paid service is mandatory for running the product. Every cost above needs founder approval before it is incurred.

### 10.3 Funding

Bootstrap on assessment revenue through the validation phase. Consider raising only when capital accelerates a validated motion, such as engineering coverage, distribution or enterprise deployment ([doc 15 §5](../strategy-and-delivery/15_INVESTOR_STRATEGY_AND_PITCH_NARRATIVE.md)). Seed readiness evidence includes:

- 3–5 or more paying customers;
- repeat use;
- references;
- a published benchmark;
- clean IP ownership;
- unit economics.

---

## 11. Milestones

| Horizon     | Milestone                                                                                                                     | Exit evidence                                                                      |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Weeks 0–2   | Founder approvals: capability sheets, benchmark spot-check, pilot price; legal paper set commissioned; sample report produced | Approved sheets; `spot-checked` ground truth; sample report on a public repository |
| Weeks 2–6   | Paid report generator built (private module); first outreach to 100 named accounts                                            | Report generated from a real repository; CRM with 100 accounts                     |
| Weeks 6–10  | First discounted design-partner assessment delivered                                                                          | Signed SOW, invoice paid, hours and corrections recorded                           |
| Weeks 10–13 | Signed release 0.1.0 (Linux, then macOS); 2–3 assessments total; first list-price proposal                                    | Release tag and checksums; feedback interviews                                     |
| Months 4–6  | Decide on Professional tier from repeat-use evidence                                                                          | At least one client asks to keep using the software                                |
| Months 6–12 | Professional tier launched if validated; first private-cloud/Enterprise conversations                                         | Paying Professional customers; Enterprise requirements captured                    |

---

## 12. Key metrics

- **North star:** how many customers pay for an assessment, trust its findings, and then want CodeAtlas to stay in their workflow ([doc 01 §9](../strategy-and-delivery/01_COMPANY_AND_PRODUCT_STRATEGY.md)).
- **Commercial:** qualified pipeline, proposal win rate, sales cycle, average contract value, assessment-to-recurring conversion.
- **Delivery:** founder hours per assessment, corrections per report, findings used by the client.
- **Product:** scan completion rate, precision and recall by relationship type, report generation success.
- **Financial:** revenue by stream (India vs international, services vs software), gross margin by offer, net burn, runway, receivables.

---

## 13. Key risks

| Risk                                                         | Impact   | Mitigation                                                                             |
| ------------------------------------------------------------ | -------- | -------------------------------------------------------------------------------------- |
| Analysis is inaccurate on client code                        | High     | Sell only approved capability-sheet scope; benchmark before claims; written exclusions |
| No recurring demand after assessments                        | Critical | Ask about continued use in every feedback interview; decide by month 6                 |
| Assessment business stays founder-dependent                  | High     | Automate the report; measure hours; standardise delivery                               |
| Platform tools (AI assistants, code graphs) absorb the value | High     | Compete on evidence, coverage and the client deliverable, not on chat                  |
| Brand conflict (CodeAtlas, ArchLens, Nexora names in use)    | High     | Trademark clearance before website and brand spend                                     |
| Pricing and playbooks are visible in the public repository   | Medium   | Accepted by the founder (LG-01); negotiate on scope, not on a hidden price floor       |
| International tax and contract complexity                    | Medium   | Accountant and lawyer before the first international invoice                           |

The full register is in [doc 19](../strategy-and-delivery/19_RISK_REGISTER_AND_DECISION_LOG.md) and [documentation/RISK_REGISTER.md](../../documentation/RISK_REGISTER.md).

---

## 14. Decisions on record

| Date        | Decision                                                                                                    |
| ----------- | ----------------------------------------------------------------------------------------------------------- |
| 14 Nov 2026 | Strategy package is the product baseline (ADR 0024)                                                         |
| 14 Nov 2026 | TypeScript/PostgreSQL first, Java/Spring second                                                             |
| 14 Nov 2026 | Open-core: engine Apache-2.0 and free; report generator and Pro features paid, in a separate private module |
| 14 Nov 2026 | ArchLens is the Claude Code skill                                                                           |
| 14 Nov 2026 | AI on by default, with an off switch (ADR 0029); off for client runs unless the SOW approves a model        |
| 15 Nov 2026 | India and international in parallel; paid assessment as entry offer; local-first execution                  |
| 15 Nov 2026 | Benchmark labels by Claude, founder spot-checks 10% before any figure is published (D-9)                    |
| 16 Nov 2026 | Repository stays public with the business documents (accepted risk LG-01)                                   |
| 16 Nov 2026 | Packaging: per-OS archive with bundled Node runtime; nothing published without separate founder approval    |

## 15. Open decisions

1. Legal entity and jurisdiction for invoicing.
2. Pilot discount level and payment milestones.
3. Licence for the paid module, and CLA vs DCO for contributions.
4. Where the paid report generator lives (private repository not yet created).
5. Professional licence unit (seat, workstation or organisation), only after repeat-use evidence.
6. Final product and company names after trademark clearance.
