# CodeAtlas Production Readiness Feature Plan

|                       |                                                                                                                                                                                                                                                                                                                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document**          | Production Readiness Feature Plan: what to build before CodeAtlas can be pitched and sold                                                                                                                                                                                                                                                                                    |
| **Version**           | 1.0                                                                                                                                                                                                                                                                                                                                                                          |
| **Date**              | 28 November 2026                                                                                                                                                                                                                                                                                                                                                             |
| **Owner**             | Founder (Amit)                                                                                                                                                                                                                                                                                                                                                               |
| **Status**            | Proposal for founder approval. Nothing in this plan has been started                                                                                                                                                                                                                                                                                                         |
| **Baseline**          | `main` at `0099c46`; gap analysis in [docs/audit/PRODUCTION_READINESS_GAP_ANALYSIS_2026-11-28.md](../audit/PRODUCTION_READINESS_GAP_ANALYSIS_2026-11-28.md)                                                                                                                                                                                                                  |
| **Related documents** | [Business Plan](BUSINESS_PLAN.md), [Expansion Plan](EXPANSION_PLAN.md), [02 PRD](../strategy-and-delivery/02_PRODUCT_REQUIREMENTS_DOCUMENT_PRD.md), [03 TDD](../strategy-and-delivery/03_TECHNICAL_DESIGN_DOCUMENT_TDD.md), [22 Release readiness](../strategy-and-delivery/22_RELEASE_READINESS_CHECKLIST.md), [Implementation roadmap](../audit/IMPLEMENTATION_ROADMAP.md) |

---

## 1. Summary

"Production ready" means different things for each way CodeAtlas will be sold. This plan defines four readiness levels and lists, for each, the features and non-engineering items still missing.

| Level                                | What can be sold                                                          | Readiness today                    | Main missing pieces                                                               |
| ------------------------------------ | ------------------------------------------------------------------------- | ---------------------------------- | --------------------------------------------------------------------------------- |
| **L1: Pilot-ready**                  | Founder-run, discounted design-partner assessment on the client's machine | **Close**: engine built and tested | Client report, contract papers, approved capability sheets, spot-checked accuracy |
| **L2: Assessment-ready**             | Architecture Intelligence Assessment at list price, repeatably            | Not ready                          | Signed release, PDF report, support policy, pilot evidence, performance data      |
| **L3: Product-ready (Professional)** | Licensed software for consultancy teams                                   | Not started                        | Paid module, licensing and activation, projects and comparison, macOS/Windows     |
| **L4: Enterprise / SaaS-ready**      | Enterprise contracts, private cloud, optional hosted service              | Not started                        | Identity, RBAC, audit, multi-tenancy, hosting, billing, compliance                |

**Recommendation.** Build L1 now, then L2. Start L3 only when clients ask to keep using the software. Start L4 only for a named Enterprise buyer, as the [Expansion Plan](EXPANSION_PLAN.md) gates set out.

### Size and owner key

| Size | Meaning                      |
| ---- | ---------------------------- |
| S    | ≤ 2 days of Claude Code work |
| M    | 3–7 days                     |
| L    | 1–3 weeks                    |
| XL   | More than 3 weeks            |

| Owner   | Meaning                                        |
| ------- | ---------------------------------------------- |
| Eng     | Engineering (Claude Code, with founder review) |
| Founder | Amit's decision or action                      |
| Counsel | A qualified lawyer or chartered accountant     |

---

## 2. What is already production-grade (verified 28 Nov 2026)

These items are built and tested. Do not rebuild them.

| Area                                                                                                           | Evidence                                                                      |
| -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Local indexing with observed / inferred / unknown evidence and file:line provenance                            | 784 Vitest tests pass (`pnpm check`, 28 Nov 2026)                             |
| TS/PostgreSQL: NestJS/Express/Next.js routes, imports, workspace packages, migrations, Kysely/ORM → tables     | Measured on Immich `e5d6eb7` (claude-labelled)                                |
| Java/Spring: Spring MVC and JAX-RS routes, JPA → tables, bean wiring, flows, Maven/Gradle modules              | Measured on PetClinic, JHipster sample, Keycloak, Conductor (claude-labelled) |
| Impact analysis with evidence classes; coverage and unresolved findings by kind                                | Tests; E2E journey                                                            |
| Versioned assessment data model, `codeatlas assessment` command and API                                        | `core/src/assessment/` tests                                                  |
| Data stays local: loopback-only service, per-start token, Host/Origin checks, network-denied CI job            | `service/src/http.ts`; CI job `egress`                                        |
| Supply chain: `pnpm audit --prod` clean, CycloneDX SBOM + SHA-256 checksums, third-party notices checked in CI | CI artifacts; audit run 28 Nov 2026                                           |
| Hostile-repository tests, credential-file exclusion, `--exclude` patterns, redacted support bundle             | `hostile-repo.test.ts`; PKG-007                                               |
| Linux x64 archive with bundled Node runtime, smoke-tested in CI                                                | CI job `package` (not released)                                               |
| Customer assessment runbook, rehearsed end to end                                                              | `documentation/operations/CUSTOMER_ASSESSMENT_RUNBOOK.md`                     |

---

## 3. Level 1: Pilot-ready (build now)

**Goal:** sign and deliver the first paid, discounted design-partner assessment with a professional deliverable. This corresponds to roadmap gates G1 and G2.

### 3.1 Product features

| ID       | Feature                                                                                                                                 | Why it matters for selling                                                  | Acceptance criteria                                                                                                                 | Size | Owner         |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ---- | ------------- |
| REP-002  | **Executive summary section** of the report: scope, what was analysed, top findings, limitations first                                  | The buyer reads this page; there is no deliverable without it               | Generated from `assessment.json` of a real repository; no hard-coded claims; snapshot test                                          | S    | Eng           |
| REP-006  | **Self-contained HTML report**: architecture, routes, tables, integrations, impact examples, evidence appendix, coverage and exclusions | The core paid deliverable; the deck has no "sample report" slide without it | Opens offline with no external requests (Playwright with network blocked); every finding links to path:line with its evidence class | M    | Eng           |
| REP-007  | **Report redaction pass**: absolute paths and secret patterns removed before delivery                                                   | Client confidentiality; prevents leaking credentials into a shared document | Tests with planted secrets and paths pass                                                                                           | S    | Eng           |
| IMP-002b | **3–5 impact examples in the report** (the export part of IMP-002)                                                                      | Impact is the feature buyers ask about first                                | Report includes selected impact paths with evidence classes and caveats                                                             | S    | Eng           |
| PRF-001  | **Sample report on a public repository** (Immich and/or Spring PetClinic)                                                               | Needed for every demo and proposal (gate G1)                                | Founder-reviewed report published in the sales folder                                                                               | S    | Eng + Founder |
| PRF-002  | **Exclusions in the web UI and API** (the CLI already has `--exclude`)                                                                  | Clients must be able to exclude sensitive folders without using the CLI     | UI control; API validation with zod; E2E step                                                                                       | S    | Eng           |

**Prerequisite (Founder):** create the private repository for the paid report module (ADR 0030), or approve another location for it. REP-002, REP-006 and REP-007 cannot start until then.

### 3.2 Trust and accuracy

| ID      | Item                                                                                                       | Acceptance criteria                                                                  | Size                      | Owner         |
| ------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------- | ------------- |
| ACC-010 | **Founder spot-check (D-9)**: fresh 10% sample per relationship type, including at least 165 Immich labels | Ground-truth files marked `spot-checked` with reviewer and date; corrections applied | S (Eng) + 1–2 h (Founder) | Eng + Founder |
| CAP-001 | **Approve the TS/PostgreSQL capability sheet**                                                             | Status changes from draft to approved; it is the scope named in the SOW              | —                         | Founder       |
| CAP-002 | **Approve the Java/Spring capability sheet**                                                               | As above                                                                             | —                         | Founder       |
| PRF-003 | **Customer-facing accuracy one-pager** with only spot-checked figures, by relationship type                | Every number traceable to `BENCHMARK_HISTORY.md`                                     | S                         | Eng           |

### 3.3 Commercial and legal (non-engineering, but blocking)

| ID      | Item                                                                                                                                                                                                            | Acceptance criteria                                | Owner             |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- | ----------------- |
| LEG-001 | Legal entity, GST registration, bank account for receipts                                                                                                                                                       | Can issue a valid tax invoice                      | Founder + Counsel |
| LEG-002 | NDA template                                                                                                                                                                                                    | Signed before scoping calls that touch client code | Counsel           |
| LEG-003 | SOW from the [doc 20 template](../strategy-and-delivery/20_CUSTOMER_PILOT_STATEMENT_OF_WORK_TEMPLATE.md), with exclusions, acceptance and a data clause (code stays on client machines; AI off unless approved) | Counsel-reviewed                                   | Counsel           |
| LEG-004 | Short MSA or terms of engagement: liability cap, warranty disclaimer, IP and confidentiality                                                                                                                    | Counsel-reviewed                                   | Counsel           |
| LEG-005 | Founder IP assignment to the company                                                                                                                                                                            | Signed                                             | Founder + Counsel |
| COM-001 | Pilot price, discount and payment milestones                                                                                                                                                                    | Recorded in the decision log                       | Founder           |

**L1 exit:** a sample report exists, the paper set is signed off by counsel, the capability sheets are approved and the benchmark is spot-checked. The first pilot can then be proposed.

---

## 4. Level 2: Assessment-ready (list price, repeatable)

**Goal:** sell the assessment at list price to clients whose own engineers install and run CodeAtlas. This corresponds to roadmap gate G3.

### 4.1 Release and installation

| ID      | Feature                                                                       | Acceptance criteria                                                           | Size | Owner         |
| ------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ---- | ------------- |
| PKG-008 | **Release 0.1.0**: tag, release notes, known issues, checksums, SBOM attached | Founder-approved GitHub release for Linux x64                                 | S    | Eng + Founder |
| PKG-009 | **Signed artifacts** (Sigstore/cosign or an equivalent free option first)     | Signature verifiable by a client using a documented command                   | M    | Eng           |
| PKG-010 | **macOS archive tested in CI** (arm64)                                        | CI job green on a macOS runner; install smoke test                            | M    | Eng           |
| PKG-011 | **Upgrade, rollback and uninstall tested**                                    | Scripted test from release N to N+1 and back; data folder handling documented | M    | Eng           |
| PKG-012 | Windows support, **only if a pilot needs it**                                 | CI job and smoke test on Windows                                              | L    | Eng           |

### 4.2 Report completeness

| ID      | Feature                                                                                                                    | Acceptance criteria                                                               | Size | Owner |
| ------- | -------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ---- | ----- |
| REP-008 | **PDF export** of the report                                                                                               | All sections render on a real repository; smoke test                              | M    | Eng   |
| REP-009 | **Report templates by package** (Discovery / Standard / Complex)                                                           | The content matches the doc 11 package scope                                      | S    | Eng   |
| REP-010 | **Branding and client details** on the report (logo, client name, engagement id)                                           | Configurable without code changes                                                 | S    | Eng   |
| REP-011 | **Findings and recommendations section**: risks such as cycles, unreferenced tables, gaps and hotspots, each with evidence | Every recommendation links to evidence; no model-generated claim without a source | M    | Eng   |

### 4.3 Analysis depth that sellable scope depends on

| ID       | Feature                                                                    | Why                                                             | Size | Owner         |
| -------- | -------------------------------------------------------------------------- | --------------------------------------------------------------- | ---- | ------------- |
| TS-007   | Column-level query links (TS/PostgreSQL)                                   | Clients ask "what uses this column" during migrations           | L    | Eng           |
| TS-008   | NestJS provider wiring, `@OnEvent` / `@OnJob` handlers, guards             | Currently unmodelled (KNOWN_LIMITATIONS); common in NestJS apps | M    | Eng           |
| JV-006   | Kafka listeners and topics                                                 | Only if a pilot needs it                                        | M    | Eng           |
| JV-009   | Optional `scip-java` path in the runbook                                   | Compiler-grade Java references where the client can build       | M    | Eng           |
| ACC-011  | Benchmark on a repository not used during development, one per stack       | Credible accuracy claim                                         | M    | Eng + Founder |
| PERF-001 | **Performance on documented hardware** (small, medium, large repositories) | Scoping and turnaround commitments                              | S    | Eng           |
| PERF-002 | Raise or remove the 20,000-file default cap, with memory guidance          | Large client monorepos                                          | M    | Eng           |

### 4.4 Operations and support

| ID      | Item                                                                                                                                          | Acceptance criteria                                              | Owner             |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ----------------- |
| OPS-001 | Support policy: contact address, severity levels, response times, support window per package                                                  | Published and referenced in the SOW                              | Founder           |
| OPS-002 | Vulnerability handling: patch SLA by severity, security advisory process                                                                      | `SECURITY.md` updated                                            | Eng + Founder     |
| OPS-003 | Refresh `documentation/RELEASE_READINESS.md` for CodeAtlas (it still lists CVForge criteria) and complete the doc 22 checklist with sign-offs | All doc 22 items marked with evidence; signed                    | Eng + Founder     |
| OPS-004 | Manual accessibility pass (keyboard, screen reader)                                                                                           | Findings fixed or listed in known limitations                    | Eng               |
| OPS-005 | Real-model AI evaluation (Ollama), only if AI features are to be sold                                                                         | `MODEL_EVALUATION.md` with citation accuracy and rejection rates | Eng + Founder     |
| COM-002 | Procurement and security pack: data-flow sheet, SBOM, notices, threat-model summary, support policy                                           | One PDF a client's security team can review                      | Eng               |
| COM-003 | Trademark clearance before website and brand spend                                                                                            | Counsel opinion                                                  | Founder + Counsel |
| COM-004 | Website with a request-an-assessment call to action and a sample report (claims per doc 14)                                                   | Live, with every claim traceable to evidence                     | Founder + Eng     |

**L2 exit:**

- a signed release is available;
- the PDF report is built;
- at least one pilot is completed, with hours and corrections recorded;
- the support policy is published;
- the doc 22 checklist is signed.

---

## 5. Level 3: Product-ready (Professional licence)

**Start only when** at least two assessment clients ask to keep using CodeAtlas themselves ([Expansion Plan §3](EXPANSION_PLAN.md)).

| ID      | Feature                                                                              | PRD reference   | Size |
| ------- | ------------------------------------------------------------------------------------ | --------------- | ---- |
| PRO-001 | Paid module packaging and licence (EULA) for the proprietary report and Pro features | ADR 0030        | M    |
| PRO-002 | Licence keys and offline-capable activation                                          | doc 10          | L    |
| PRO-003 | Saved projects and workspaces                                                        | PRD P1          | M    |
| PRO-004 | Repeat analysis and baseline comparison ("what changed since the last assessment")   | FR-016          | L    |
| PRO-005 | Multi-repository projects with explicit boundaries                                   | PRD P1          | L    |
| PRO-006 | Stable, documented public API (OpenAPI) with contract tests                          | FR-017          | M    |
| PRO-007 | Thin, permission-scoped MCP adapter for AI coding agents                             | FR-018          | M    |
| PRO-008 | Update channel: in-product version check (opt-in) and signed updates                 | doc 10          | M    |
| PRO-009 | Windows support (if not done in L2)                                                  | PRD portability | L    |
| PRO-010 | Opt-in, privacy-preserving product telemetry with no source content                  | PRD §11         | M    |

---

## 6. Level 4: Enterprise and SaaS-ready

### 6.1 Enterprise (customer-controlled deployment)

**Start only for** a named Enterprise buyer with a defined requirement and budget.

| ID      | Feature                                                                                 | PRD reference | Size           |
| ------- | --------------------------------------------------------------------------------------- | ------------- | -------------- |
| ENT-001 | Multi-user server mode with a server database (PostgreSQL) replacing single-user SQLite | FR-019        | XL             |
| ENT-002 | Identity: OIDC/SAML SSO, user and organisation model                                    | PRD P2        | L              |
| ENT-003 | Role-based access control per project                                                   | PRD P2        | L              |
| ENT-004 | Audit events (who ran what, who exported what)                                          | FR-019        | M              |
| ENT-005 | Policy management: retention, allowed repositories, AI on/off by policy                 | PRD P2        | M              |
| ENT-006 | Container image and infrastructure-as-code for the customer's cloud (Helm/Terraform)    | doc 10        | L              |
| ENT-007 | Secrets-manager integration; private-repository access via customer credentials         | doc 10        | M              |
| ENT-008 | Sandboxed execution of repository scripts (validation runs) in isolated runners         | Threat model  | L              |
| ENT-009 | CI integration: architecture drift and impact checks on pull requests                   | FR-020        | L              |
| ENT-010 | Backup, restore and upgrade procedures, with tests                                      | doc 10        | M              |
| ENT-011 | Independent security assessment (penetration test)                                      | doc 06        | Counsel/vendor |

### 6.2 Hosted SaaS (only if demand justifies it, per doc 10)

None of the following exists today. All of it comes on top of the Enterprise items.

| Area            | Required features                                                                                                          |
| --------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Tenancy         | Tenant isolation in storage and compute; per-tenant encryption keys; a dedicated single-tenant option                      |
| Ingestion       | GitHub/GitLab app integration for private repositories, with least-privilege scopes; DNS-rebinding-safe fetching           |
| Billing         | Plans, metering, payment provider (Razorpay for India, Stripe or equivalent internationally), invoices, GST/VAT            |
| Operations      | Production CI/CD, monitoring and alerting, structured logs without source content, on-call, incident response, status page |
| Data protection | Encryption at rest and in transit, retention and deletion enforcement, data-residency options                              |
| Compliance      | Terms of service, privacy policy, DPA, subprocessor list, SLA with service credits, SOC 2 Type I → II or ISO 27001 path    |

**Caution.** A hosted service changes the core promise ("your code never leaves your environment"). Offer it as a separate edition, never as a replacement for local-first operation.

---

## 7. Recommended sequence

```
Founder actions (this week)          Engineering
─────────────────────────────        ───────────────────────────────────────────
CAP-001/002 approve sheets     ┐
ACC-010 spot-check             ├──►  PRF-003 accuracy one-pager
COM-001 pilot price            │
Create private report repo     ┴──►  REP-002 → REP-006 → REP-007 → IMP-002b → PRF-001 sample report
LEG-001..005 with counsel             PRF-002 exclusions in UI
        │                                      │
        └──────────────► L1 exit: first design-partner pilot ◄──┘
                                       │
                         PKG-008/009 signed release, REP-008 PDF,
                         PERF-001, OPS-001..004, COM-002
                                       │
                         L2 exit: list-price assessments
                                       │
                         L3 only on repeat-use evidence → L4 only for a named Enterprise buyer
```

**Indicative effort to L1 (engineering):** about 2–3 weeks once the private repository exists. Founder and counsel items run in parallel. **To L2:** a further 3–5 weeks, plus at least one delivered pilot. These are planning estimates, not commitments.

---

## 8. What must not be claimed until done

Per the [doc 14 claims policy](../strategy-and-delivery/14_MARKETING_WEBSITE_AND_PRODUCT_PITCH.md) and `CLAUDE.md` §1:

| Claim                                   | Allowed when                                                                      |
| --------------------------------------- | --------------------------------------------------------------------------------- |
| Any precision or recall figure          | After ACC-010 (spot-checked)                                                      |
| "Supported" for a stack                 | After its capability sheet is approved                                            |
| "Signed, verified installer"            | After PKG-009                                                                     |
| macOS or Windows support                | After the CI job for that OS is green                                             |
| AI-assisted findings                    | After OPS-005                                                                     |
| SOC 2 / ISO / "secure by certification" | Never, without completed independent assurance                                    |
| "Production ready"                      | Only for the level whose exit criteria are met, stated with version, OS and stack |
