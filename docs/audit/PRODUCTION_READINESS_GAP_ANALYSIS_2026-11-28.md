# CodeAtlas: production readiness and sellability gap analysis

**Date:** 28 Nov 2026 · **Repository:** `amitkumarsingh1697/codeatlas`, `main` at `0099c46` (PR #33, 22 Nov 2026) · **Type:** audit only. Nothing was built or changed.

**Compared against:** strategy package docs 00–23 (mainly 10, 11, 17, 20, 22), the 14 Nov audit (gap analysis, roadmap with gates G1–G5, capability matrix, risk register), the 15 Nov legal review, the 15 Nov benchmark spot-check packet, the 24 Nov resume brief, the 22 Nov client pitch deck, and your recorded decisions (open-core, TS/Postgres first then Java, a paid assessment as the entry offer, local-first, AI on by default).

**Evidence labels:** **Verified** means I checked it today (ran a command, read the code, or queried GitHub). **From docs** means the repository's own records say so and I did not re-run it. **Inferred** means a judgement without direct proof. **Unknown** means nothing I can see answers it.

---

## 1. Verdict

**You cannot honestly sell CodeAtlas as a production-ready SaaS today, and the plan never intended you to.** Doc 10 puts hosted SaaS last, "only after customer demand and security/legal architecture justify it". None of the SaaS layer exists (no accounts, no tenants, no billing, no hosting). That is by design, not an oversight.

**What you can sell now** is a **founder-run, discounted design-partner pilot** of the Architecture Intelligence Assessment, on one TypeScript/PostgreSQL or Java/Spring repository, run on the client's machine with AI off. The engine side is strong. But four things still stand between you and the **first invoice**:

1. **There is no client-facing report.** The paid report generator (REP-002, REP-006 to REP-008) was never built, because it waits on a private repository that has not been created. Today a run produces `assessment.json` and `brain.html`, and you would have to write the report by hand.
2. **There are no signed contract papers.** There is only a SOW _template_, marked "legal review required". You have no NDA, MSA or data-processing terms, and no confirmed legal entity to invoice from.
3. **None of the accuracy figures can be quoted.** Every benchmark is still `claude-labelled`. Your 10% spot-check (D-9) was never recorded, so the "100% precision/recall" rows are for internal engineering use only.
4. **You have not approved the capability sheets.** The TS/Postgres sheet (CAP-001) is still a "draft for founder approval", and a SOW must name its supported scope from an approved sheet.

**Before list price** (₹1.5–3L / $5–7.5K, gate G3), you also need a released and signed installer, a completed pilot, and the doc 22 release checklist signed off.

---

## 2. What has been built since the 14 Nov audit (verified)

| Area                       | State                                                                                                                                                                                                                                                                                                                                                                                                                                  | Evidence                                                                                 |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Test suite                 | **784 Vitest tests passed today** (`pnpm check`, exit 0), up from 637 at the audit                                                                                                                                                                                                                                                                                                                                                     | Ran 28 Nov 2026 in the cloud container                                                   |
| Dependencies               | `pnpm audit --prod`: no known vulnerabilities                                                                                                                                                                                                                                                                                                                                                                                          | Ran 28 Nov 2026                                                                          |
| CI on `main`               | Green on `0099c46` (run #70)                                                                                                                                                                                                                                                                                                                                                                                                           | GitHub Actions, verified                                                                 |
| Open PRs / releases / tags | 0 open PRs, **0 releases, 0 tags**                                                                                                                                                                                                                                                                                                                                                                                                     | GitHub, verified                                                                         |
| Merged work                | PRs #2–#33: governance, rule catalogue, assessment data model, NestJS/Spring/JAX-RS routes, impact with evidence classes, Kysely/JPA/migrations → tables, Spring beans, controller→service→repository flows, Maven/Gradle modules, workspace packages, benchmark tooling, egress-denied CI job, hostile-repo tests, notices + SBOM, token rotation, customer runbook, support bundle, `--exclude`, Linux installer archive, pitch deck | `git log`, verified                                                                      |
| Assessment output          | `codeatlas assessment` and `GET /api/repos/:id/assessment` emit a versioned JSON model with routes, tables, entry points, integrations, evidence counts, coverage and unresolved items                                                                                                                                                                                                                                                 | `core/src/assessment/`, from docs + code read                                            |
| Data stays local           | Binds to 127.0.0.1; a per-start token; Host/Origin checks; CI proves zero outbound traffic while indexing Immich                                                                                                                                                                                                                                                                                                                       | `service/src/http.ts`, CI job `egress`, verified by code read                            |
| Sales material             | Client pitch deck v1 (PPTX/PDF), presenter script, design guide                                                                                                                                                                                                                                                                                                                                                                        | `/mnt/project-files/client-pitch-deck/`, verified present. Not tested in real PowerPoint |

Most of the engineering in roadmap sprints 0, 2, 4 and 5 is done. Sprint 1 (the report) is blocked on the engine side only. Sprint 3 (the TS gate) waits on your approval. Sprint 6 (the pilot) has not started.

---

## 3. Doc 22 release readiness checklist, item by item

| Item                                           | Status                     | Notes                                                                                                                                      |
| ---------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Product**                                    |                            |                                                                                                                                            |
| All P0 requirements implemented                | ❌                         | The REP-002, 006, 007 and 008 report items are not built (blocked by ADR 0030 on the private repo)                                         |
| User journeys complete                         | ⚠️ Partial                 | The CLI and web journeys work (1 E2E journey, from docs). The "deliver a report" journey does not exist                                    |
| Empty, partial, unsupported and failure states | ✅ Largely                 | Coverage caps, gaps by kind, and hostile-repo tests (from docs)                                                                            |
| Report export reviewed                         | ❌                         | There is no report to review                                                                                                               |
| Known limitations published                    | ✅                         | `KNOWN_LIMITATIONS.md` is detailed and current for the engine                                                                              |
| **Quality**                                    |                            |                                                                                                                                            |
| Unit, integration and E2E pass                 | ✅ / ⚠️                    | 784 unit/integration tests pass (verified). I did not re-run E2E today; the docs say 1 journey passes                                      |
| Accuracy benchmark complete and reproducible   | ⚠️                         | The scripts are reproducible, but the labels are not human-reviewed (D-9), and Immich has 1,646 labels needing a new packet of 165 or more |
| Performance on documented hardware             | ❌                         | Only 4 Nov benchmarks, with no stated hardware spec for clients                                                                            |
| Upgrade, rollback, uninstall tested            | ❌ / ⚠️                    | Uninstall and data deletion are in the runbook. Upgrade and rollback are not tested, and there is no release to upgrade from               |
| Accessibility review                           | ⚠️                         | Automated axe scans only; no manual audit                                                                                                  |
| **Security**                                   |                            |                                                                                                                                            |
| Threat model reviewed                          | ⚠️                         | The threat model exists. No independent review (Unknown)                                                                                   |
| Path, symlink and archive tests                | ✅                         | `hostile-repo.test.ts` (from docs)                                                                                                         |
| Secret redaction verified                      | ⚠️                         | Credential files are listed but not read, and the support bundle is redacted. The **report** redaction pass (REP-007) is not built         |
| Outbound network tested                        | ✅                         | CI egress job (verified it exists and CI is green)                                                                                         |
| Dependencies scanned                           | ✅                         | `pnpm audit` clean today                                                                                                                   |
| SBOM generated                                 | ✅                         | CI artifact `sbom` (from docs)                                                                                                             |
| Release artifacts signed                       | ❌                         | Signing is deferred, nothing is published, and macOS has no CI runner                                                                      |
| No open critical/high findings                 | Unknown                    | No external pen test or code review has been done                                                                                          |
| **Operations**                                 |                            |                                                                                                                                            |
| Installation guide                             | ✅                         | `INSTALL.md`, plus a runbook that is rehearsed end to end                                                                                  |
| Support contact and response policy            | ❌                         | There is no support email or response-time policy                                                                                          |
| Vulnerability disclosure                       | ⚠️                         | `SECURITY.md` points to GitHub private reporting only, with no patch SLA                                                                   |
| Diagnostics redacted                           | ✅                         | `support-bundle` (PKG-007)                                                                                                                 |
| Backup and deletion                            | ✅ (local)                 | A per-engagement data folder, deleted in one step                                                                                          |
| Release notes and known issues                 | ⚠️                         | The CHANGELOG is still "Unreleased 0.1.0"                                                                                                  |
| **Commercial**                                 |                            |                                                                                                                                            |
| Licence and third-party notices                | ✅ engine / ❌ paid module | The engine is Apache-2.0 with notices. The paid-module licence is undecided                                                                |
| Pricing and terms approved                     | ❌                         | Doc 11 prices are hypotheses, and there are no terms                                                                                       |
| Website claims match capabilities              | Unknown                    | No CodeAtlas website found. The deck follows a measured-vs-illustrative rule                                                               |
| Demo uses authorised data                      | ✅                         | Public repos (Immich, PetClinic) at pinned commits                                                                                         |
| Customer contract / SOW approved               | ❌                         | Template only                                                                                                                              |
| **Approval sign-offs**                         | ❌                         | None signed                                                                                                                                |

**Tally:** about 12 met, 10 partial, 11 not met or unknown. The unmet items are almost all commercial, legal and release work, not engine work.

---

## 4. Prioritised gap list

### P0: blocks the first paid (discounted) pilot

| #   | Gap                                                                                                                                      | What it blocks                                                                                                          | Owner                                                                          | Fastest fix                                                                                                                                                           | Evidence                                                                   |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 1   | **No client-facing report.** The generator is unbuilt, and the private repo for it does not exist (only public repos are on your GitHub) | Gate G1 (show a sample report), G2 (pilot), the deck's missing "sample report" slide                                    | **You**: create the private repo, or say to build the generator somewhere else | Short term, a hand-written sample report from the Immich `assessment.json`. Proper fix, build REP-002/006/007/008 (roughly 2–3 weeks of work, M+M+S+M in the roadmap) | Verified (repo list, SPRINT_PLAN)                                          |
| 2   | **No contract set.** There is a SOW template only; no NDA, MSA, DPA or engagement letter                                                 | Taking money and receiving client code lawfully. The legal review says DPDP and GDPR Art. 28 processor terms are needed | You + a lawyer                                                                 | One-engagement paper set: NDA + SOW (with doc 20 exclusions) + a short data clause (code stays on the client's machine, AI off)                                       | Verified (doc 20 says "legal review required"; legal review LR items open) |
| 3   | **Legal entity, invoicing and IP assignment** (who signs, who invoices, GST)                                                             | Issuing a valid invoice and signing the SOW                                                                             | You + a CA/lawyer                                                              | Confirm the entity and GST registration                                                                                                                               | **Unknown**: nothing in project files shows an entity exists               |
| 4   | **Accuracy not human-reviewed** (D-9 spot-check not recorded)                                                                            | Quoting any precision or recall in the SOW, deck or calls                                                               | You (about 1–2 hours)                                                          | I generate a fresh 10% packet (≥165 Immich lines plus the Java files), you tick it, I mark the files `spot-checked`                                                   | Verified (no `spot-checked` status in ground-truth files)                  |
| 5   | **Capability sheets not approved** (the TS/Postgres one is still a draft; Java's was never formally signed off)                          | The SOW's "Stack/framework: confirmed supported scope" line                                                             | You                                                                            | Read and approve or edit the two sheets                                                                                                                               | Verified (sheet header)                                                    |
| 6   | **Pilot price and terms** (discount level, payment milestones, revision window)                                                          | The proposal                                                                                                            | You                                                                            | Pick one doc 11 tier and a pilot discount                                                                                                                             | From docs (doc 11: prices are hypotheses)                                  |

### P1: blocks the list-price assessment (gate G3) and repeatable delivery

| #   | Gap                                                                                                                                                                                      | What it blocks                                                                                            | Evidence                                    |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| 7   | **No release:** 0 tags, the archive is unpublished and unsigned, macOS is untested, Windows is unsupported. Clients would install from source and need network access for `pnpm install` | A client engineer running it alone; enterprise IT security review                                         | Verified (GitHub releases/tags; ADR 0028)   |
| 8   | **No pilot run yet** (PIL-001 to PIL-006): no hours recorded, no correction rate, no reference client or case study                                                                      | Pricing confidence, a reference logo, gate G3                                                             | Verified (no pilot records)                 |
| 9   | **Real-model AI unverified** (no `MODEL_EVALUATION.md`). AI is on by default, but the legal rule says AI is off for client runs                                                          | Selling any AI feature, and any "AI" claim in the pitch                                                   | Verified (file absent; risk K-01 "Blocked") |
| 10  | **Support and security operations:** no support contact, severity levels, response times or patch SLA                                                                                    | Enterprise procurement, and the doc 22 operations section                                                 | Verified (SECURITY.md, no support policy)   |
| 11  | **Performance and scale on stated hardware**, plus a tested upgrade path and rollback                                                                                                    | Scoping large client monorepos (Twenty hit the 20k-file cap)                                              | From docs                                   |
| 12  | **Trademark clearance:** "CodeAtlas", "ArchLens" and "Nexora" are all in use by others, and ArchLens is the riskiest                                                                     | Brand spend, domain, website                                                                              | From docs (legal review LG-02)              |
| 13  | **Public repo holds your pricing, financial model and negotiation playbook** (accepted risk LG-01)                                                                                       | A prospect can read your price floor before negotiating. You accepted this; I am noting it, not re-asking | From docs                                   |
| 14  | **Stale governance docs:** `RELEASE_READINESS.md` still lists CVForge criteria, and `IMPLEMENTATION_STATUS.md`'s last evidence run is 15 Nov with 710 tests                              | Due diligence, and your own release sign-off                                                              | Verified (read both files)                  |
| 15  | **Manual accessibility audit**                                                                                                                                                           | Doc 22 quality item; some enterprise buyers                                                               | From docs                                   |

### P2: blocks selling the software itself (Professional/Enterprise licences, doc 11 §3)

| #   | Gap                                                                                                             | Evidence                                                            |
| --- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| 16  | No paid module or Pro features, and its licence is undecided (ADR 0030)                                         | Verified                                                            |
| 17  | No licence keys or activation, offline licence strategy or update channel                                       | Verified (no such code)                                             |
| 18  | Single user, single machine by design; no team sharing or roles                                                 | Verified (KNOWN_LIMITATIONS, code)                                  |
| 19  | No customer private-cloud deployment (doc 10 second stage): no IaC, secrets-manager integration or audit events | Verified (`infrastructure/` holds only a local Ollama compose file) |
| 20  | EULA / software licence terms for the commercial build                                                          | Verified absent                                                     |

### P3: what a hosted SaaS would still need (deliberately deferred in doc 10)

None of this exists today (verified by reading the code: the service is loopback-only with a single session token, and storage is local SQLite).

| Layer                | Missing                                                                                                                                                     |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identity             | User accounts, organisations, SSO/SAML/OIDC, roles, audit log of user actions                                                                               |
| Multi-tenancy        | Tenant isolation in storage and compute, per-tenant encryption keys, a server database (SQLite `node:sqlite` is single-process and experimental in Node 22) |
| Secure ingestion     | Private-repo access (GitHub App / tokens). Public clone today is https and public only, and the DNS-rebinding residual risk (A16) matters on a server       |
| Sandboxing           | CodeAtlas can run a repo's own `test`/`build` scripts. On a shared server that is remote code execution, so it needs isolated runners or must be disabled   |
| Billing              | Plans, metering, payment provider (Stripe/Razorpay), invoices, GST/VAT handling                                                                             |
| Hosting and ops      | Cloud account, IaC, CI/CD to production, backups and restore tests, monitoring, alerting, on-call, incident response, status page                           |
| Security assurance   | External pen test, secure SDLC evidence, SOC 2 / ISO 27001 path (big buyers will ask), data-retention enforcement                                           |
| Legal                | Terms of service, privacy policy for hosted processing, DPA, subprocessor list, cross-border transfer terms, SLA with service credits                       |
| Positioning conflict | Your core pitch is "your code never leaves your machine". A hosted SaaS asks clients to upload code, which is the thing the target buyers cannot do         |

**Inferred effort:** several months of engineering plus ongoing hosting and compliance costs. That is not justified until assessments show repeat demand, as doc 10 says.

---

## 5. Recommended next steps (for your approval; nothing started)

1. **This week (you, about half a day):** approve or edit the two capability sheets, do the D-9 spot-check packet, and decide the pilot price.
2. **Unblock the report:** either create a private repo for the report generator (per ADR 0030) or say to build it here behind a clear boundary. Meanwhile I can hand-write one sample report from the Immich run, so the deck and sales calls have something to show (gate G1).
3. **Lawyer (paid, your call on cost):** NDA + SOW + data clause for one engagement, plus entity and IP-assignment confirmation. This is the one item I cannot do for you.
4. **Then run the first discounted design-partner pilot** on the client's machine, AI off, from a tagged commit, and record hours and corrections.
5. **Before list price:** cut and sign release 0.1.0 (Linux first), write a support policy, refresh `RELEASE_READINESS.md` for CodeAtlas, and sign the doc 22 checklist.
6. **Do not start SaaS work** until at least 2–3 paid assessments show a need for recurring software use.

---

## 6. What I did not check

- I did not run the Playwright E2E or `pnpm format:check` today, and I did not install and run the Linux archive.
- I did not check outside sources (trademark databases, competitor changes since 14 Nov, current GST rules).
- I did not read every strategy document line by line. I focused on 10, 11, 17, 20 and 22, the audit roadmap, and the gap analysis.
- Whether a legal entity exists is unknown.
