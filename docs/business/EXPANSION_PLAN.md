# CodeAtlas Expansion Plan

|                       |                                                                                                                                                                                                                                                                                                                                                             |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document**          | Expansion Plan                                                                                                                                                                                                                                                                                                                                              |
| **Version**           | 1.0                                                                                                                                                                                                                                                                                                                                                         |
| **Date**              | 28 November 2026                                                                                                                                                                                                                                                                                                                                            |
| **Owner**             | Founder (Amit)                                                                                                                                                                                                                                                                                                                                              |
| **Status**            | Draft for founder approval                                                                                                                                                                                                                                                                                                                                  |
| **Related documents** | [Business Plan](BUSINESS_PLAN.md), [Production Readiness Feature Plan](PRODUCTION_READINESS_FEATURE_PLAN.md), [01 Strategy](../strategy-and-delivery/01_COMPANY_AND_PRODUCT_STRATEGY.md), [10 Packaging and deployment](../strategy-and-delivery/10_PACKAGING_DEPLOYMENT_OPERATIONS.md), [11 Pricing](../strategy-and-delivery/11_PRICING_AND_PACKAGING.md) |

> **Purpose.** This plan sets out how CodeAtlas grows after the first paid assessments, along five axes:
>
> 1. offer (assessment to software);
> 2. stack coverage;
> 3. deployment model;
> 4. customer segment;
> 5. geography.
>
> Every expansion step is **gated on evidence**, not on dates. A step starts only when the gate before it is met. All figures are hypotheses. This plan does not commit to building any feature. Each phase still needs founder approval, as the project's work rule requires.

---

## 1. Expansion principles

1. **Earn the right to expand.** Do not add a stack, a deployment mode or a market until the current one has paying customers and measured accuracy.
2. **One new axis at a time.** Avoid launching a new stack, a new market and a new deployment mode in the same quarter.
3. **Stay local-first until customers ask otherwise.** A hosted service contradicts the core promise ("your code never leaves your environment"), so it comes last and only on clear demand.
4. **Keep the open-core line clean.** Expansion features that monetise (reports, team features, governance) go in the private paid module. Engine improvements stay Apache-2.0 ([ADR 0030](../../documentation/architecture/adr/0030-open-core-boundary.md)).
5. **Publish what is supported.** Each new stack ships with a capability sheet and a benchmark before it is sold.

---

## 2. Expansion stages at a glance

| Stage | Name                              | Main move                                                         | Entry gate                                                                      | Indicative horizon |
| ----- | --------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------ |
| 0     | Foundation                        | Sell and deliver the first assessments                            | P0 items in the [Feature Plan](PRODUCTION_READINESS_FEATURE_PLAN.md) closed     | Now – month 3      |
| 1     | Repeatable assessments            | Standardise delivery; list price; India + international           | 3 paid assessments; hours per assessment falling                                | Months 3–6         |
| 2     | Professional software             | Licensed, repeat-use product for consultancy teams                | At least 2 clients ask to keep using the software                               | Months 6–12        |
| 3     | Enterprise and private deployment | Team features, governance, customer-cloud deployment              | Professional customers renewing; an Enterprise buyer with a defined requirement | Months 12–24       |
| 4     | Platform and ecosystem            | Partners, integrations, agent/MCP access, optional hosted service | Enterprise reference customers; demand for integrations or hosting              | Month 24+          |

The horizons are planning guides only. The gates decide the timing.

---

## 3. Axis 1: offer expansion (services → software)

| Step | Offer                                             | What is added                                                                                             | Gate                                                             |
| ---- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| 1    | Discovery / Standard / Complex assessment         | Generated report, findings workshop                                                                       | Report generator built; legal papers in place                    |
| 2    | Re-assessment and comparison                      | Second run against a new commit; "what changed" report                                                    | A client returns for a second run                                |
| 3    | Consultancy toolkit (Professional)                | Licensed CodeAtlas with report generation for the consultancy's own engineers to run on their client work | Repeat-use requests; per-seat or per-organisation unit validated |
| 4    | Embedded in client engagements                    | The consultancy uses CodeAtlas on every modernisation engagement and resells the report                   | Partner agreement; white-label report option                     |
| 5    | Continuous architecture intelligence (Enterprise) | CI integration, baselines and architecture drift alerts                                                   | Enterprise requirement and budget owner identified               |

**Assessment-to-recurring conversion** is the key metric for this axis. If no client asks for continued use by month 6, revisit the recurring model before building Professional features ([doc 19](../strategy-and-delivery/19_RISK_REGISTER_AND_DECISION_LOG.md), R7).

---

## 4. Axis 2: technology stack expansion

### 4.1 Current state (28 Nov 2026)

| Stack                                                                                                       | Engine state                                                                            | Commercial state                                                       |
| ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| TypeScript / Node / PostgreSQL (NestJS, Express, Next.js; Kysely, Prisma, TypeORM, Drizzle; SQL migrations) | Built and measured on Immich (claude-labelled)                                          | Capability sheet drafted, awaiting approval; first to sell             |
| Java / Spring (Spring MVC, JAX-RS, JPA, Spring beans, Maven/Gradle)                                         | Built and measured on PetClinic, JHipster sample, Keycloak, Conductor (claude-labelled) | Capability sheet written; second to sell, scope limited to what passed |
| 70+ other languages (tree-sitter grammars, structure and syntax)                                            | Inventory, structure and syntax links                                                   | Not sold as supported assessment scope                                 |

### 4.2 Expansion order (hypothesis, to be confirmed by discovery demand)

| Order | Stack                                       | Why                                         | Main engineering work                                           | Gate to sell                                           |
| ----- | ------------------------------------------- | ------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------ |
| 1     | TypeScript / PostgreSQL                     | Compiler-backed; strongest measured results | Report, column-level links, NestJS provider wiring and events   | Capability sheet approved; spot-checked benchmark      |
| 2     | Java / Spring Boot                          | Large legacy modernisation market           | Kafka topics, profiles, `scip-java` path, a second Maven corpus | Java benchmark on a repository not used in development |
| 3     | Kotlin / Spring                             | Common in modern JVM shops                  | Kotlin bean wiring and JPA                                      | Corpus and benchmark                                   |
| 4     | C# / .NET (ASP.NET Core, EF Core)           | Very common in enterprise modernisation     | Route adapter, EF Core mappings, solution/project model         | Demand from at least 2 qualified prospects             |
| 5     | Python (Django, FastAPI, SQLAlchemy)        | Data-heavy and internal tools               | Route and ORM adapters; scip-python already supported           | Demand from at least 2 qualified prospects             |
| 6     | Legacy (COBOL, PL/SQL-heavy, older Java EE) | High-value modernisation work               | Specialised parsing; likely partner-led                         | Partner or anchor customer funding                     |

A stack is **sold** only when it has the six things doc 02 §9 requires:

- a golden corpus;
- a documented precision/recall method;
- framework scenarios;
- documented limitations;
- regression tests in CI;
- an approved customer-facing capability sheet.

---

## 5. Axis 3: deployment model expansion

Order follows [doc 10](../strategy-and-delivery/10_PACKAGING_DEPLOYMENT_OPERATIONS.md).

| Step | Deployment                                                        | Who runs it          | What must exist first                                                                                                                                                                                               |
| ---- | ----------------------------------------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Local CLI and web UI on the client's machine (today, from source) | Client engineer      | Runbook (done)                                                                                                                                                                                                      |
| 2    | Signed installer: Linux, then macOS, then Windows                 | Client engineer      | Signing, release hosting, CI on each OS, upgrade/uninstall tests                                                                                                                                                    |
| 3    | Customer-controlled private cloud (client's own account/VPC)      | Client platform team | Container image, IaC, secrets-manager integration, multi-user access, audit events, upgrade/rollback procedure                                                                                                      |
| 4    | On-premises / air-gapped                                          | Client IT            | Offline installation bundle, offline licence activation, documented update process                                                                                                                                  |
| 5    | Hosted SaaS (CodeAtlas-operated)                                  | CodeAtlas            | Tenant isolation, secure private-repo ingestion, sandboxed execution, billing, encryption, backups, monitoring, incident response, ToS/DPA/subprocessors, an external security assessment, a SOC 2 / ISO 27001 path |

**Hosted SaaS is deliberately last.** It suits a different buyer, one who is willing to upload code. It should be considered only if repeated customer requests and the economics justify it. Even then, the likely first form is a **single-tenant, dedicated environment per customer**, not a shared multi-tenant service.

---

## 6. Axis 4: customer segment expansion

| Order | Segment                                                               | Buying trigger                                      | Offer                         | Notes                                                                    |
| ----- | --------------------------------------------------------------------- | --------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------ |
| 1     | Boutique and mid-sized modernisation consultancies (30–500 engineers) | New client engagement needing discovery             | Assessment, then Professional | Initial ICP                                                              |
| 2     | Software product companies with legacy platforms                      | Re-platforming, team turnover, M&A integration      | Assessment, then Professional | Direct end-client sales                                                  |
| 3     | Technical due-diligence providers and PE/VC advisors                  | Acquisition diligence on a target's codebase        | Fixed-scope diligence report  | Needs a strong confidentiality story and fast turnaround                 |
| 4     | Large IT services firms (practice level)                              | Standardising discovery across many engagements     | Enterprise / partner licence  | Long procurement; enter through a practice head, not central procurement |
| 5     | Enterprises' internal platform and architecture teams                 | Architecture governance, drift, change impact in CI | Enterprise                    | Needs Stage 3 features                                                   |

---

## 7. Axis 5: geographic expansion

India and international run in parallel from the start (decision of 15 Nov 2026). Expansion here means moving from founder-led outreach to repeatable channels.

| Phase                   | India                                                                                 | International                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| A. Founder-led (now)    | Bengaluru, Pune, Hyderabad, NCR, Chennai consultancies; personal network and LinkedIn | US, UK, Europe, Australia boutique modernisation consultancies; remote delivery |
| B. Referral and content | Case studies (with written permission); meet-ups and talks                            | Published benchmarks; technical articles; open-source community                 |
| C. Partners             | Partner programme with consultancies reselling assessments                            | Resellers or delivery partners in the US/UK; marketplace listings if relevant   |
| D. Local presence       | Sales hire when pipeline justifies it                                                 | Sales or partner manager in one region once a cluster of customers exists       |

### Prerequisites by region (professional advice required)

| Region        | Before the first invoice                                                                                                                                                                                   |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| India         | Entity, GST registration, invoicing format, DPDP Act processor terms                                                                                                                                       |
| International | Export-of-services and LUT/GST treatment, foreign exchange receipt rules, withholding tax and tax treaty position, GDPR Art. 28 data-processing terms for EU clients, governing law and dispute resolution |

---

## 8. Partnerships and ecosystem (Stage 4)

| Partnership                              | Value                                                 | Gate                                                                            |
| ---------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------- |
| Consultancy delivery partners            | Distribution; partners run assessments with CodeAtlas | Standardised delivery and a partner agreement                                   |
| Cloud and modernisation programmes       | Visibility in modernisation funding programmes        | Reference customers                                                             |
| AI coding agents via a thin MCP adapter  | Agents use CodeAtlas evidence as grounded context     | Stable, permission-scoped API (PRD FR-017, FR-018); measured agent-task benefit |
| CI platforms (GitHub Actions, GitLab CI) | Drift and impact checks on pull requests              | Enterprise demand (PRD FR-020)                                                  |

---

## 9. Team expansion

| Trigger                                                               | Hire or contract                                                        |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Founder delivery hours limit pipeline (about 3–4 assessments a month) | Delivery architect (contract first)                                     |
| Second stack sold at scale                                            | Stack-specialist engineer                                               |
| Enterprise and private-cloud deals                                    | Platform and security engineer                                          |
| Repeatable pipeline above founder capacity                            | Sales or partnerships lead                                              |
| Any team member                                                       | Contributor IP assignment and confidentiality agreements in place first |

---

## 10. Funding linked to expansion

| Stage | Funding approach                                                                                                                                                                                                |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0–1   | Bootstrapped on assessment revenue                                                                                                                                                                              |
| 2     | Bootstrapped or a small angel round if Professional demand is proven and engineering is the constraint                                                                                                          |
| 3     | Seed round to fund Enterprise features, private deployment, security assurance and sales, once [doc 15 §4](../strategy-and-delivery/15_INVESTOR_STRATEGY_AND_PITCH_NARRATIVE.md) seed-readiness evidence exists |
| 4     | Later rounds only for validated platform or international scale                                                                                                                                                 |

---

## 11. Expansion scorecard (review quarterly)

| Signal            | Expand when                                                      | Pause or rethink when                                   |
| ----------------- | ---------------------------------------------------------------- | ------------------------------------------------------- |
| Paid assessments  | 3+ delivered with paid invoices                                  | Fewer than 1 paid in 90 days after disciplined outreach |
| Repeat use        | 2+ clients ask to keep using CodeAtlas                           | No client wants continued use by month 6                |
| Delivery hours    | Falling per assessment as reports automate                       | Rising or flat after report automation                  |
| Accuracy          | Spot-checked benchmark meets the published sheet on a new corpus | Clients report material missed or wrong findings        |
| Stack demand      | 2+ qualified prospects ask for the same unsupported stack        | Demand scattered across many stacks                     |
| Deployment demand | An Enterprise buyer specifies private cloud and has budget       | Requests without a budget owner                         |

---

## 12. Open decisions for the founder

1. Confirm the stack order after TypeScript/PostgreSQL and Java/Spring (C#/.NET vs Python vs Kotlin) once discovery data exists.
2. Choose the Professional licence unit (seat, workstation or organisation).
3. Decide whether a partner/white-label programme is part of Stage 2 or Stage 4.
4. Decide whether a dedicated single-tenant hosted option is ever offered, and on what trigger.
