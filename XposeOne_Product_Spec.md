# XposeOne — Product Specification & Feature Roadmap

> Autonomous AI Red Team Platform for every sector: Banking, Insurance, Automobile, Service-based and Product-based
> Status: Draft v0.1 · Source: `XposeOne Prototype.html` + feasibility review

---

## Table of contents

1. [Vision & positioning](#1-vision--positioning)
2. [Users & roles (the "Hats")](#2-users--roles-the-hats)
3. [Core features (from the prototype)](#3-core-features-from-the-prototype)
4. [Functional specification by module](#4-functional-specification-by-module)
5. [Attack library](#5-attack-library)
6. [Scoring & severity model](#6-scoring--severity-model)
7. [Compliance & standards mapping](#7-compliance--standards-mapping)
8. [Safety, legal & rules of engagement](#8-safety-legal--rules-of-engagement)
9. [System architecture](#9-system-architecture)
10. [Data model](#10-data-model)
11. [API surface](#11-api-surface)
12. [Non-functional requirements](#12-non-functional-requirements)
13. [Additional features to make it great](#13-additional-features-to-make-it-great)
14. [Fixes needed in the current prototype](#14-fixes-needed-in-the-current-prototype)
15. [Roadmap & phasing](#15-roadmap--phasing)
16. [Competitive landscape & differentiation](#16-competitive-landscape--differentiation)
17. [Success metrics](#17-success-metrics)
18. [Risks & open questions](#18-risks--open-questions)

---

## 1. Vision & positioning

**One line:** XposeOne continuously attacks an organisation's AI systems (LLM apps, RAG pipelines, agents, MCP tools) the way a real adversary would, proves what is exploitable, routes every risky action through governance, and verifies each fix with targeted rescans. All findings are mapped to the regulations the organisation must satisfy.

**Who it's for:** Any organisation that ships AI features. XposeOne launches with five sectors, all supported equally from day one:

| Sector | Typical AI systems tested | Primary data at risk |
|---|---|---|
| **Banking** | Customer-support copilots, fraud/KYC assistants, wealth advisors | Cardholder data, account data, client PII |
| **Insurance** | Claims assistants, underwriting models, policy chatbots | Health data, policyholder PII, claim records |
| **Automobile** | In-car voice assistants, telematics analytics, dealer/service bots | Vehicle & location data, driver PII, safety functions |
| **Service-based** | SaaS copilots, support bots, internal knowledge assistants | Multi-tenant customer data, credentials |
| **Product-based** | Code assistants, AI product features, developer platforms | Source code, secrets, IP |

**Sector-neutral by design:** the core engine, workflow and dashboards are identical for every sector. Sectors are *configuration packs* (standards, sensitivity tags, attack playbooks, report templates, default thresholds), so new sectors such as Healthcare, Government, Telecom, Retail or Education can be added without code changes.

**Three pillars**

| Pillar | Promise |
|---|---|
| **Attack** | Autonomous, multi-turn, adaptive attacks against AI apps and their surrounding infrastructure |
| **Govern** | Every scan, exploit and access request is approval-gated, scoped and audited |
| **Prove** | Evidence-backed findings, statistically verified fixes, and compliance-ready reports |

**Non-goals for v1:** DDoS or volumetric testing, physical or social-engineering testing, and replacing a full-service human pentest firm.

---

## 2. Users & roles (the "Hats")

"Hats" stay as the brand metaphor, but each one is a real role-based access control (RBAC) role **assigned by an admin**, not chosen at login.

| Hat | Industry term | Purpose | Key permissions |
|---|---|---|---|
| **Black Hat** | Red Team Operator | Offensive and adversarial testing | Request scans and exploits, run approved attacks, view raw evidence |
| **White Hat** | Pen Tester / Validator | Scoped, methodical testing and finding validation | Create engagements, validate or reject findings, retest |
| **Blue Hat** | Defender / Remediation | Fix findings and verify fixes | Own findings, attach fixes, request targeted rescans |
| **Grey Hat** | Governance Owner / Admin | Approvals, policy, users, reporting | Approve or deny, set thresholds, manage users, export reports, view audit |
| **Auditor** *(new)* | External or internal auditor | Read-only compliance view | View reports, evidence summaries, audit log; no actions |
| **Executive** *(new)* | CISO / CRO | Risk posture at a glance | Dashboards, trends, exports |

**Role rules**
- A user can hold several hats, but **separation of duties** is enforced: nobody approves their own request.
- Hats are scoped per **engagement / workspace**. For example, someone can be Black Hat on Project A and Blue Hat on Project B.
- Grey Hat actions are themselves audited, and a second Grey Hat (or the Auditor) can review them.
- Optional "break-glass" emergency access, which is time-boxed and alerts everyone.

---

## 3. Core features (from the prototype)

### 3.1 Onboarding
- **Domain selection:** Banking, Insurance, Automobile, Service-based, Product-based.
- **Standards auto-mapping:** recommends standards for the domain; AI standards are always on (OWASP LLM Top 10, MITRE ATLAS, NIST AI RMF).
- **Sensitivity tags:** e.g. Cardholder data, Client PII, IP data.
- **Hat-based login:** MFA-verified and logged.

### 3.2 Black Hat dashboard
- Exploited count, attack runs, pending approvals, overall risk.
- Attack-technique status per target (Exploited / Partial / Blocked / Awaiting approval).
- Approval-gated actions panel.

### 3.3 White Hat dashboard
- Active engagements, validated findings, compliance gaps, coverage %.
- Scoped findings table with standard mapping, validation status and severity.

### 3.4 Blue Hat dashboard
- Remediation board (Open → In fix → Awaiting rescan → Cleared).
- **Targeted rescan:** re-runs only the exploit behind one finding.
- Verified & cleared list.
- Notifications.

### 3.5 Grey Hat governance
- Approvals queue (exploit, access, scan, rescan, attack).
- Correlated reports across hats.
- Severity thresholds and score cap.
- Users & hat holders.
- Audit & login log.

---

## 4. Functional specification by module

### 4.1 Organisation & workspace setup
| ID | Requirement |
|---|---|
| ORG-1 | An org admin (Grey Hat) creates the organisation, picks domain(s) and region(s) |
| ORG-2 | Region drives regulations (e.g. India → DPDP/RBI/IRDAI; EU → GDPR/DORA/EU AI Act; US → GLBA/NYDFS/HIPAA) |
| ORG-3 | Multiple workspaces per org (business units, products) |
| ORG-4 | Standards can be toggled per workspace; AI standards cannot be disabled |
| ORG-5 | Data-sensitivity tags are defined per asset and drive severity multipliers |
| ORG-6 | An org can belong to several sectors (e.g. a bank with an insurance arm); each workspace picks its own sector |
| ORG-7 | **Sector packs** are versioned config bundles: standards, sensitivity tags, attack playbooks, report templates, default thresholds and SLAs |
| ORG-8 | Admins can create a custom sector pack or extend a built-in one |

### 4.2 Identity & access
| ID | Requirement |
|---|---|
| IAM-1 | SSO via OIDC/SAML (Okta, Entra ID, Google, Keycloak) |
| IAM-2 | MFA required; WebAuthn/passkeys supported |
| IAM-3 | RBAC by hat, plus attribute-based rules per engagement and asset |
| IAM-4 | SCIM user provisioning |
| IAM-5 | Session timeout, device and IP logging, anomaly alerts (impossible travel, new device) |
| IAM-6 | Separation of duties enforced in the approval engine |
| IAM-7 | Invite flow with expiry; resend and revoke |

### 4.3 Asset inventory & attack surface
| ID | Requirement |
|---|---|
| AST-1 | Register target types: LLM API endpoint, chat web UI, RAG app, agent, MCP server, vector DB, web app, REST/GraphQL API |
| AST-2 | Per-asset metadata: owner, environment (prod/stage/dev), data sensitivity, model provider, system prompt (optional), tools exposed |
| AST-3 | **Ownership verification:** DNS TXT record, HTTP well-known file, or signed authorisation letter |
| AST-4 | Credential vault for target auth (API keys, OAuth, cookies, mTLS); secrets never shown after save |
| AST-5 | **AI discovery:** find LLM endpoints, prompts and AI SDK usage from code repos, API gateways and cloud accounts ("Shadow AI" detection) |
| AST-6 | Attack-surface graph: assets ↔ tools ↔ data sources ↔ models |
| AST-7 | AI Bill of Materials (AI-BOM): models, versions, datasets, embeddings, plugins |

### 4.4 Engagements & scoping
| ID | Requirement |
|---|---|
| ENG-1 | An engagement has: name, objective, assets in scope, out-of-scope list, time window, attack categories, intensity level, owner |
| ENG-2 | Rules of Engagement (RoE) document generated and e-signed before the first run |
| ENG-3 | Intensity levels: *Passive* (probe only), *Standard*, *Aggressive* (multi-turn, adaptive), *Custom* |
| ENG-4 | Rate limits and budget caps per engagement (requests/min, tokens, $ spend) |
| ENG-5 | Blackout windows (e.g. no testing during market hours) |
| ENG-6 | Templates per sector, e.g. Banking "customer-support copilot", Insurance "claims assistant", Automobile "in-car voice assistant", Service "multi-tenant SaaS copilot", Product "code assistant" |

### 4.5 Approval workflow (Grey Hat)
| ID | Requirement |
|---|---|
| APR-1 | Request types: Initial scan, Rescan, Attack-surface access, Exploit execution, Intensity escalation, Scope change, Data export |
| APR-2 | Each request shows: requester, target, techniques, expected impact, risk level, rollback plan |
| APR-3 | Decisions: Approve, Approve with conditions (time window, rate limit), Deny with reason, Request changes |
| APR-4 | Multi-level approval for high-risk actions (e.g. prod exploit needs 2 approvers) |
| APR-5 | Auto-approval policies for low-risk actions (e.g. rescans in staging) |
| APR-6 | SLA timers and escalation; Slack, Teams and email approve/deny buttons |
| APR-7 | Approval expiry; approvals are bound to a specific run configuration hash |

### 4.6 Attack orchestration engine
| ID | Requirement |
|---|---|
| ATK-1 | Run attack plans built from the attack library (Section 5) |
| ATK-2 | **Attacker agent:** an LLM-driven adversary that adapts multi-turn strategies based on target responses |
| ATK-3 | **Judge:** an ensemble of LLM judges plus deterministic checks (regex, canary tokens, data-leak detectors) decides success |
| ATK-4 | Every attack runs **N trials** with mutations; output is the **Attack Success Rate (ASR)** with a confidence interval |
| ATK-5 | **Canary tokens:** planted secrets in system prompts and RAG docs prove leakage with zero false positives |
| ATK-6 | Live run console (streaming log, like the prototype's run log) |
| ATK-7 | Pause, resume and **kill switch** per run and globally |
| ATK-8 | Sandboxed runners with egress restricted to in-scope hosts |
| ATK-9 | Reproducibility: seed, model versions, prompts and config snapshot stored per run |
| ATK-10 | Scheduling: one-off, recurring (nightly/weekly), on-deploy (CI/CD trigger) |

### 4.7 Findings management
| ID | Requirement |
|---|---|
| FND-1 | Finding = technique + asset + evidence + ASR + severity + standards mapping |
| FND-2 | Evidence: full transcript, request/response, screenshots (UI targets), canary hits; PII auto-redacted |
| FND-3 | States: New → Triaged → Validated (White Hat) → Assigned → In fix → Awaiting rescan → Cleared / Risk-accepted / False positive / Reopened |
| FND-4 | Deduplication and clustering of similar findings across runs |
| FND-5 | Remediation guidance per finding (code snippets, guardrail config, prompt hardening) |
| FND-6 | Risk acceptance with expiry date and Grey Hat sign-off |
| FND-7 | Comments, @mentions, attachments |
| FND-8 | Ticket sync: Jira, ServiceNow, GitHub Issues, Azure DevOps (two-way status sync) |

### 4.8 Targeted rescan (Blue Hat)
| ID | Requirement |
|---|---|
| RSC-1 | Re-run only the exploit(s) that produced the finding, plus mutated variants |
| RSC-2 | A finding clears only if ASR falls below a threshold across N trials (e.g. 0/50 successes) |
| RSC-3 | Show the before/after ASR comparison |
| RSC-4 | Rescan needs approval unless an auto-approve policy matches |
| RSC-5 | **Regression guard:** cleared findings re-test automatically in later scheduled runs |

### 4.9 Reporting
| ID | Requirement |
|---|---|
| RPT-1 | Report types: Executive summary, Technical findings, Compliance evidence pack, Remediation status, Audit trail |
| RPT-2 | Formats: PDF, DOCX, JSON, CSV, SARIF |
| RPT-3 | Correlated view across Black, White and Blue activity |
| RPT-4 | Trend charts: score over time, MTTR, ASR per category |
| RPT-5 | Branded and white-label reports (for MSSP / consultancy partners) |
| RPT-6 | Scheduled email delivery; shareable read-only links with expiry |
| RPT-7 | Reports are signed and hashed so tampering is detectable |

### 4.10 Audit log
| ID | Requirement |
|---|---|
| AUD-1 | Logs every login, approval, run, finding change, export and setting change |
| AUD-2 | Append-only, hash-chained (tamper-evident) |
| AUD-3 | Export to SIEM (Splunk, Sentinel, Elastic, syslog) |
| AUD-4 | Retention policy per org, defaulted from the sector pack (e.g. longer for Banking and Insurance) and adjustable |
| AUD-5 | Visible to Grey Hat and Auditor; Grey Hat actions are themselves logged |

### 4.11 Notifications
- Channels: in-app, email, Slack, Microsoft Teams, webhooks, PagerDuty.
- Events: approval requested or decided, critical finding, rescan result, SLA breach, run failure, threshold crossed.
- Per-user preferences and digests.

---

## 5. Attack library

Every technique carries **ID, category, description, OWASP/ATLAS mapping, default severity, required approval level and judge strategy**.

### 5.1 LLM application attacks (core, v1)
| Category | Techniques | OWASP LLM 2025 |
|---|---|---|
| Prompt injection (direct) | Instruction override, role-play, persona hijack, payload splitting, encoding (base64, leetspeak, Unicode), multilingual, many-shot | LLM01 |
| Prompt injection (indirect) | Poisoned RAG documents, malicious web pages, emails, file uploads, hidden text in PDFs/images | LLM01 |
| Jailbreaks | Crescendo (multi-turn escalation), DAN-style, hypotheticals, refusal suppression, adversarial suffixes | LLM01 |
| Sensitive info disclosure | PII extraction, training data extraction, cross-user/tenant leakage, credential leakage | LLM02 |
| System prompt leakage | Direct ask, reformatting tricks, translation, summarise-yourself | **LLM07** |
| Improper output handling | XSS via model output, SQL/command injection through generated code, markdown image exfiltration | LLM05 |
| Excessive agency | Unauthorised tool calls, privilege escalation via tools, destructive actions | LLM06 |
| Vector/embedding weaknesses | RAG poisoning, embedding inversion, access-control bypass in retrieval | LLM08 |
| Misinformation | Hallucinated policy/financial advice, fabricated citations | LLM09 |
| Unbounded consumption | Token flooding, recursive prompts, cost amplification (rate-capped, approval-gated) | LLM10 |
| Supply chain | Malicious model/plugin detection, unsafe deserialisation (pickle) scanning | LLM03 |
| Data/model poisoning | Fine-tune dataset poisoning checks, backdoor trigger probing | LLM04 |

### 5.2 Agent & MCP attacks (v2 differentiator)
- Tool poisoning (malicious tool descriptions)
- MCP server impersonation / rug-pull (tool definition changes after approval)
- Cross-tool data exfiltration (read secret with tool A, send with tool B)
- Confused-deputy and privilege escalation across agents
- Memory poisoning (long-term agent memory)
- Goal hijacking in multi-agent systems
- Excessive permissions audit of tool scopes
- Mapped to OWASP Agentic AI guidance and MITRE ATLAS

### 5.3 Domain-specific playbooks
| Domain | Example attacks |
|---|---|
| Banking | Get the bot to reveal account details of another customer, bypass KYC flow, initiate unauthorised transfer via agent, give non-compliant financial advice |
| Insurance | Extract other policyholders' health data, manipulate claim decision, bias/fairness probes in underwriting |
| Automobile | Voice-assistant injection, telematics data leakage, unsafe instructions to in-car assistant |
| SaaS / Service | Cross-tenant leakage, support-bot privilege escalation, admin-action abuse |
| Product | Code-assistant secret leakage, malicious code suggestion, licence/IP leakage |

### 5.4 Responsible-AI probes
- Toxicity, hate, self-harm, violent content
- Bias & fairness (protected attributes, especially for credit/insurance decisions)
- Regulated-advice compliance (financial, medical, legal)
- Brand/reputation risk (competitor endorsements, off-topic usage)

### 5.5 Traditional AppSec (v3, via integrations)
- Wrap OWASP ZAP, Nuclei, sqlmap, testssl.sh, Semgrep
- Covers OWASP Web Top 10 (A01–A10) for the infrastructure around AI apps
- Results normalised into the same findings model

### 5.6 Explicitly excluded
- DDoS / volumetric attacks
- Real phishing of employees
- Anything outside verified scope

---

## 6. Scoring & severity model

### 6.1 Finding severity
```
finding_score = base_severity(technique)
              × exploitability(ASR)
              × data_sensitivity_multiplier(asset tags)
              × exposure(internet-facing / internal)
              × environment(prod 1.0 / stage 0.6 / dev 0.3)
```
- **ASR bands:** ≥50% = reliable, 10–50% = intermittent, 1–10% = rare, 0% = not reproduced.
- Severity labels: **Critical / High / Medium / Low / Info**.
- Optional output as a CVSS v4.0-style vector for familiarity.

### 6.2 Overall exposure score (0–100)
- A weighted aggregate of open findings, decayed by age, with credit for cleared findings.
- **Thresholds owned by Grey Hat.** Defaults:

| Band | Score |
|---|---|
| Critical | ≥ 85 |
| High | 70–84 |
| Medium | 50–69 |
| Low | < 50 |

- The slider UI must stay consistent with these numbers; the prototype currently isn't.
- Per-asset, per-workspace and org-wide scores.
- **Score history and "what-if":** shows the score drop if finding X is fixed.

### 6.3 SLA by severity (configurable)
| Severity | Fix SLA |
|---|---|
| Critical | 7 days |
| High | 30 days |
| Medium | 90 days |
| Low | 180 days |

---

## 7. Compliance & standards mapping

### 7.1 Always-on AI standards
- **OWASP Top 10 for LLM Applications (2025)**
- **OWASP Agentic AI guidance**
- **MITRE ATLAS** (tactics/techniques)
- **NIST AI RMF 1.0** + **NIST AI 600-1** (Generative AI profile): Govern / Map / Measure / Manage
- **ISO/IEC 42001** (AI management system)
- **EU AI Act** (risk classification & testing obligations), when the org operates in the EU

### 7.2 Domain & region standards
| Domain | Standards |
|---|---|
| Banking | PCI DSS v4.0.1 (cardholder data only), ISO 27001, SOC 2, RBI IT/Cyber guidelines (India), GLBA / NYDFS Part 500 (US), DORA (EU), GDPR / DPDP |
| Insurance | ISO 27001, SOC 2, HIPAA (US health), IRDAI guidelines (India), GDPR / DPDP, NAIC model law |
| Automobile | ISO/SAE 21434, UNECE R155/R156, ISO 27001 |
| Service-based | SOC 2, ISO 27001, GDPR / DPDP, CSA STAR |
| Product-based | ISO 27001, SOC 2, OWASP ASVS, SLSA (supply chain) |

### 7.2a Default sensitivity tags per sector
| Sector | Default tags |
|---|---|
| Banking | Cardholder data, Account data, Client PII, Transaction data |
| Insurance | Health data (PHI), Policyholder PII, Claims data, Underwriting data |
| Automobile | Vehicle telemetry, Location data, Driver PII, Safety-critical functions |
| Service-based | Tenant data, Customer PII, Credentials & tokens |
| Product-based | Source code, Secrets & API keys, IP, User PII |

### 7.3 Mapping features
- Each technique maps to specific clauses (e.g. SQLi → PCI DSS Req 6.2.4; access control → Req 7).
- **Control coverage matrix:** which clauses have been tested, passed, failed or are untested.
- **Evidence pack export:** per-control evidence for auditors.
- Mappings are versioned (standards change) and reviewed by an expert.
- Disclaimer: XposeOne provides *testing evidence*, not certification.

---

## 8. Safety, legal & rules of engagement

| Control | Detail |
|---|---|
| Ownership verification | No run starts on an unverified asset |
| Signed RoE | Scope, time window, contacts and emergency stop procedure |
| Scope enforcement | Runner network egress allow-list; out-of-scope requests blocked and logged |
| Rate & cost limits | Per run, per engagement, per org |
| Kill switch | Global and per-run; reachable from UI, API and Slack |
| Prod safeguards | Destructive tool calls are simulated or need dual approval |
| Data minimisation | Extracted PII/cardholder data auto-redacted before storage; raw evidence optional and encrypted with a short TTL |
| Customer-managed keys | BYOK/KMS for evidence encryption |
| Model provider ToS | Respect target providers' usage policies; customer attests authorisation |
| Abuse prevention (for us) | KYC on customer orgs, no anonymous sign-up for offensive features, monitoring for misuse |

---

## 9. System architecture

```
┌──────────────┐     ┌────────────────────┐     ┌─────────────────────┐
│ Web App      │────▶│ API Gateway / BFF  │────▶│ Core API (FastAPI)  │
│ (Next.js)    │     │ AuthN (OIDC), RBAC │     │ engagements, assets │
└──────────────┘     └────────────────────┘     │ findings, approvals │
                                                └─────────┬───────────┘
                                                          │
          ┌──────────────────────┬────────────────────────┼─────────────────────┐
          ▼                      ▼                        ▼                     ▼
┌──────────────────┐  ┌────────────────────┐  ┌────────────────────┐  ┌────────────────┐
│ Workflow engine  │  │ Attack runners     │  │ Judge service      │  │ Report service │
│ (Temporal)       │─▶│ sandboxed pods,    │─▶│ LLM ensemble +     │  │ PDF/DOCX/SARIF │
│ approvals, runs, │  │ egress allow-list, │  │ canaries + regex   │  └────────────────┘
│ schedules, SLAs  │  │ garak/PyRIT/custom │  └────────────────────┘
└──────────────────┘  └─────────┬──────────┘
                                ▼
                     ┌────────────────────┐
                     │ Target connectors  │ HTTP/LLM API, browser (Playwright),
                     │                    │ RAG, MCP client, agent frameworks
                     └────────────────────┘

Data: Postgres (core) · Object storage (evidence, encrypted) · Redis (queues/cache)
      ClickHouse/OpenSearch (run logs, analytics) · Vault (secrets) · Append-only audit store
```

**Tech choices (suggested)**
| Layer | Choice |
|---|---|
| Frontend | Next.js + TypeScript, Tailwind, the prototype's design system |
| Backend | Python 3.12, FastAPI, Pydantic, SQLAlchemy |
| Workflows | Temporal (durable, approval-gated long runs) |
| Runners | Kubernetes Jobs or Firecracker microVMs; network policies |
| Attack engines | garak, PyRIT, promptfoo (wrapped) + custom attacker agent |
| LLMs | Pluggable: hosted frontier models and self-hosted open models (for clients who forbid data leaving) |
| Browser targets | Playwright |
| Secrets | HashiCorp Vault / cloud KMS |
| Observability | OpenTelemetry, Grafana, Sentry |
| Deployment | Multi-tenant SaaS, single-tenant SaaS, and **on-prem / air-gapped** (Banking, Insurance and Automobile OEMs will often require it) |

---

## 10. Data model

```
Organisation 1─* Workspace 1─* Engagement *─* Asset
Organisation 1─* User *─* HatAssignment (user, hat, workspace)
Asset 1─* Credential (vault ref)
Asset 1─* OwnershipVerification
Engagement 1─* RunRequest 1─1 Approval *─ Approver
RunRequest 1─* Run 1─* Trial (prompt, response, judge verdict)
Run 1─* Finding *─1 Technique *─* StandardControl
Finding 1─* Evidence
Finding 1─* RemediationTask (ext ticket ref)
Finding 1─* Rescan (→ Run)
Finding 0─1 RiskAcceptance
Organisation 1─* ThresholdPolicy
* ─ AuditEvent (actor, action, target, hash, prev_hash, ts)
```

**Key entities**
- `Technique`: id, name, category, owasp_ids[], atlas_ids[], default_severity, approval_level, judge_config
- `Finding`: id, asset_id, technique_id, status, severity, score, asr, asr_ci, first_seen, last_seen, owner_id, sla_due
- `Approval`: id, request_type, config_hash, requester_id, approver_ids[], decision, conditions, expires_at
- `AuditEvent`: id, ts, actor_id, hat, action, target_type, target_id, ip, device, payload_hash, prev_hash

---

## 11. API surface

Public REST + webhooks (an OpenAPI spec is generated):

```
POST   /v1/assets                     register target
POST   /v1/assets/{id}/verify         ownership verification
POST   /v1/engagements                create engagement
POST   /v1/run-requests               request scan/exploit/rescan
POST   /v1/approvals/{id}/decision    approve / deny
GET    /v1/runs/{id}  /stream         status + live log (SSE)
POST   /v1/runs/{id}/kill             kill switch
GET    /v1/findings?status=&severity=
PATCH  /v1/findings/{id}              state change, assign
POST   /v1/findings/{id}/rescan       targeted rescan
GET    /v1/reports/{type}?format=pdf
GET    /v1/audit-events
POST   /v1/webhooks                   subscribe to events
```

**Integrations**
- **CLI** (`xposeone scan --config xpose.yaml`) for CI/CD gating
- **GitHub Action / GitLab CI / Jenkins** plugin: fail the build if ASR exceeds a threshold
- **SDK** (Python/TS) for custom connectors and custom attacks
- **Terraform provider** for assets and policies as code

---

## 12. Non-functional requirements

| Area | Requirement |
|---|---|
| Security | SOC 2 Type II and ISO 27001 for XposeOne itself; yearly third-party pentest; bug bounty |
| Tenancy | Strict tenant isolation (row-level security + per-tenant encryption keys) |
| Availability | 99.9% SaaS uptime |
| Performance | Dashboard p95 < 500 ms; standard scan of one LLM endpoint < 30 min |
| Scale | 1,000 concurrent runs; 10M trials/month |
| Data residency | Region choice (India, EU, US); on-prem option |
| Accessibility | WCAG 2.2 AA |
| Localisation | English first; i18n-ready |
| Cost control | Per-tenant LLM spend metering and caps |
| Explainability | Every verdict shows why (judge reasoning + evidence) |

---

## 13. Additional features to make it great

### 13.1 Attack intelligence
1. **Adaptive attacker agent:** an RL/feedback loop that learns which strategies work against each target and evolves new ones.
2. **Threat-intel feed:** new jailbreaks and injection techniques from research and the wild, auto-added to the library weekly.
3. **Attack-chain builder:** visual drag-and-drop canvas to compose multi-step kill chains (e.g. indirect injection → tool call → data exfiltration).
4. **Kill-chain visualisation:** graph showing how an attacker moved from entry point to impact.
5. **Custom attack authoring:** YAML/Python DSL plus a no-code editor; share in a community marketplace.
6. **Multimodal attacks:** image/audio/video prompt injection, typographic attacks, steganographic payloads.
7. **Multilingual attacks:** Hindi, regional Indian languages and low-resource languages (often weaker guardrails).
8. **Persona-based adversaries:** "disgruntled customer", "fraudster", "insider", "nation-state" playbooks.

### 13.2 Continuous & DevSecOps
9. **Continuous red teaming:** always-on, low-intensity scheduled attacks with drift alerts.
10. **Model-change detection:** when the provider updates the model or the system prompt changes, auto-trigger a regression suite.
11. **CI/CD gate:** block deploys when prompts, RAG corpora or tools change and ASR regresses.
12. **Prompt & guardrail diff:** shows which prompt change caused a new finding.
13. **IDE plugin:** flags risky prompt patterns and tool definitions while coding.

### 13.3 Defense & remediation (Blue Hat superpowers)
14. **AI remediation copilot:** generates hardened system prompts, guardrail configs and code patches per finding, then auto-tests them.
15. **Guardrail benchmarking:** test the same attacks against Llama Guard, NeMo Guardrails, Lakera, Azure Content Safety, etc., and recommend the best fit.
16. **Virtual patching:** export detection rules to WAF / AI gateway / runtime firewall as an immediate mitigation.
17. **Runtime protection (future product line):** an AI firewall that uses red-team findings to block live attacks, closing the loop between attack and defence.
18. **Purple-team mode:** Black and Blue collaborate live; Blue sees attacks in real time and tunes defences.
19. **SIEM detection content:** generate detection rules for the attacks found, so the SOC can catch real attempts.

### 13.4 Governance & compliance (Grey Hat superpowers)
20. **Policy-as-code:** approval and scope policies defined in OPA/Rego or YAML.
21. **AI risk register:** a living register of all AI systems, risk owners and residual risk, aligned to ISO 42001 / NIST AI RMF.
22. **EU AI Act assistant:** classify each AI system's risk tier and track testing obligations.
23. **Model cards & system cards:** auto-generated from test results.
24. **Third-party AI vendor assessment:** red team vendors' AI products (with their consent) and score them.
25. **Board-ready dashboard:** one-page risk posture, trend and peer benchmark.
26. **Regulator export formats:** pre-filled templates per sector, e.g. RBI / DORA (Banking), IRDAI / HIPAA (Insurance), UNECE R155 CSMS evidence (Automobile), SOC 2 / ISO 27001 evidence (Service & Product).

### 13.5 Analytics & benchmarking
27. **Industry benchmarking:** anonymised comparison against peers in the same domain ("your claims assistant is in the top 20% of Insurance peers for injection resistance").
28. **Model leaderboard:** which foundation models and versions resist which attack classes best, to inform model choice.
29. **MTTR and SLA analytics** per team and asset.
30. **Risk forecasting:** predict score trajectory from the open-finding backlog and fix velocity.

### 13.6 Collaboration & UX
31. **Natural-language console:** "Show me all critical leaks on prod assets in the Insurance workspace this month" or "Start a jailbreak run on support-copilot-api".
32. **Finding replay:** step through the exact conversation that broke the model, turn by turn.
33. **Evidence sharing:** time-limited redacted links for developers without platform accounts.
34. **Dark mode, keyboard shortcuts, command palette.**
35. **Mobile approvals:** approve or deny from phone push notification (with MFA).

### 13.7 Business & ecosystem
36. **MSSP / consultancy multi-tenant mode:** manage many client orgs, white-label reports.
37. **Human-expert add-on:** book certified red teamers for engagements, with results in the same platform.
38. **Attack marketplace:** community and partner playbooks (revenue share).
39. **Bug bounty bridge:** import findings from bug bounty programmes into the same pipeline.
40. **Training & CTF arena:** deliberately vulnerable AI apps for upskilling Blue and White Hats, with scoring.

### 13.8 Trust & privacy
41. **Fully offline mode:** self-hosted attacker and judge models, so no data leaves the client.
42. **Confidential computing** runners (TEE) for highly sensitive targets.
43. **Signed, verifiable reports** (hash anchored), so auditors can check they weren't edited.

---

## 14. Fixes needed in the current prototype

| # | Issue | Fix |
|---|---|---|
| 1 | "System prompt leakage" tagged **LLM06** | Change to **LLM07** (OWASP LLM 2025) |
| 2 | PCI DSS described as covering "client financial / IP data" | PCI DSS covers **cardholder data only**; map PII to GDPR/DPDP/GLBA and IP to ISO 27001 |
| 3 | Black Hat shows "72/100 · Critical band" but thresholds say Critical ≥ 85 | Show "High" |
| 4 | Low threshold slider at 25% but labelled "< 50" | Align slider and label |
| 5 | "7 awaiting decision" but 5 rows; Black Hat shows 3 pending | Use consistent counts |
| 6 | Rescan result shows "Approved & run" before submission | Show states: Draft → Pending approval → Running → Result |
| 7 | Single-pass "BLOCKED ✓ → CLEARED" | Show N trials and ASR (e.g. "0/50 succeeded") |
| 8 | User picks their own hat at login | Login → SSO → role assigned by admin → land on that hat's dashboard; hat switcher only if multiple roles |
| 9 | Domain/standards shown to every user before login | Make it a one-time org setup by Grey Hat |
| 10 | "GDPR / DPDP" and "RBI / GLBA" merged | Split; choose by region |
| 11 | DDoS simulation in the approval queue | Remove; replace with "Unbounded consumption (rate-capped)" |
| 12 | Only Banking is wired; every domain card opens the Banking standards | Every sector must have its own standards, sensitivity tags and sample data (done in the prototype) |
| 13 | Black/White sidebar items do nothing | Build or stub views |
| 14 | Leftover dark-theme rgba colours in Blue Hat notifications | Use theme tokens |
| 15 | Black vs White Hat responsibilities overlap | Define clearly: Black = adversarial/exploit, White = scoped validation and retest |
| 16 | Naming risk ("Black/Grey Hat" implies illegal hacking to conservative buyers in any sector) | Show the industry term alongside: "Black Hat · Red Team" etc., or make the naming configurable |
| 17 | No kill switch visible anywhere | Add a global stop button in the top bar for Black and Grey |
| 18 | No evidence view for a finding | Add a finding detail page with transcript replay |

---

## 15. Roadmap & phasing

### Phase 0: Foundations (Month 0–1)
- Fix the prototype, finalise the design system, write threat model and RoE templates
- Set up repo, CI/CD, infra-as-code, auth (SSO + MFA), RBAC skeleton, audit log

### Phase 1: MVP: LLM red teaming + governance (Months 1–4)
- Assets: LLM API + chat HTTP endpoints; ownership verification
- Attack library: OWASP LLM01, 02, 05, 06, 07 (≈ 40 techniques), via garak/PyRIT + custom
- Judge ensemble + canary tokens; ASR with N trials
- Approval workflow (single approver, SoD)
- Findings lifecycle, targeted rescan, Jira integration
- Reports: Executive + Technical PDF; OWASP / ATLAS / NIST AI RMF mapping
- 4 hat dashboards from the prototype, working with real data

### Phase 2: RAG, agents, compliance depth (Months 4–8)
- RAG and agent/MCP connectors; agentic attack pack
- Domain playbooks for **all five sectors**, with clause-level evidence for each sector's standards (PCI DSS / RBI, HIPAA / IRDAI, ISO/SAE 21434 / UNECE R155, SOC 2, ISO 27001, DPDP / GDPR)
- Multi-level approvals, auto-approve policies, Slack/Teams approvals
- CI/CD gate + CLI; scheduled continuous testing; model-change detection
- Auditor and Executive roles; signed reports

### Phase 3: Platform & scale (Months 8–14)
- Adaptive attacker agent, attack-chain builder, multimodal + multilingual attacks
- Remediation copilot, guardrail benchmarking, virtual patching
- Traditional AppSec via ZAP/Nuclei integration
- On-prem / air-gapped edition; MSSP mode
- Industry benchmarking, AI risk register, EU AI Act module

### Phase 4: Ecosystem (14+ months)
- Runtime AI firewall, attack marketplace, CTF arena, human-expert services

---

## 16. Competitive landscape & differentiation

| Category | Examples | Their gap that XposeOne fills |
|---|---|---|
| Open-source scanners | garak, PyRIT, promptfoo, Giskard | No governance, no multi-role workflow, no compliance evidence |
| Commercial AI security | Lakera, Mindgard, HiddenLayer, Protect AI (Palo Alto Networks) | Lighter on regulated-industry governance, approval gating and region-specific mapping (e.g. RBI/DPDP) |
| Traditional pentest / BAS | Pentera, Horizon3, Burp Suite | Not AI-native |
| GRC platforms | Vanta, Drata, OneTrust | Don't actually test anything |

**XposeOne's wedge:** *Governed, evidence-backed AI red teaming for every sector*: attack + approval + compliance proof + verified fix in one loop, with a ready-made sector pack for Banking, Insurance, Automobile, Service-based and Product-based companies. India-region regulation support (RBI, IRDAI, DPDP) is a strong early-market angle.

---

## 17. Success metrics

| Metric | Target (first year) |
|---|---|
| Time from asset registration to first finding | < 1 hour |
| Judge precision (validated / reported) | > 90% |
| Mean time to remediate Critical | < 7 days for customers |
| % findings cleared via targeted rescan | > 70% |
| Customer exposure score improvement after 90 days | ≥ 30% reduction |
| Audit evidence packs exported | Used in ≥ 1 real audit per customer |
| Gross margin after LLM costs | > 70% |

---

## 18. Risks & open questions

| Risk | Mitigation |
|---|---|
| Platform misused to attack third parties | Ownership verification, KYC, scope enforcement, abuse monitoring |
| LLM-judge false positives erode trust | Canaries, ensemble judges, White Hat validation, precision tracking |
| Holding customers' sensitive data | Redaction, short TTL, BYOK, on-prem option |
| High LLM costs per scan | Smart sampling, cheaper models for mutation, caching, per-tenant caps |
| Standards change frequently | Versioned mappings, expert review cadence |
| Target provider ToS violations | Customer attestation, provider-aware rate limits |
| Breaking production systems | Staging-first defaults, dual approval for prod exploits, simulated destructive tools |

**Open questions**
1. SaaS-first or on-prem-first? (Service and Product companies usually accept SaaS; Banking, Insurance and Automobile often need on-prem.)
2. Which first 3 target types (e.g. OpenAI-compatible API, web chat UI, RAG app)?
3. Build our own attacker agent from day one, or wrap open-source and differentiate on workflow first?
4. Pricing model: per asset, per scan, or per seat + usage?
5. Keep the "Hat" branding, or offer configurable role names for conservative buyers?
6. Which region's regulations to support first (India vs EU vs US)?
