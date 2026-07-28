# ArchitectureReview

# AI-Driven Security Architecture Review on Pull Requests

## A multi-agent workflow for IEC 62443-4-2 conformance and secure-design enforcement, engineered for near-zero blocking false positives

**Version:** 1.0
**Date:** 28 July 2026
**Platform:** GitHub + GitHub Actions
**Scope:** Architecture diagrams (diagrams-as-code and images), wiki/markdown design documents, and the code / IaC that accompanies them
**Author:** Prepared for Rajni

---

## 1. Executive summary

This document specifies a pull-request-triggered, multi-agent review system that evaluates architecture changes against **ISA/IEC 62443-4-2 component requirements** and a codified set of **secure design principles**, and publishes the result as a PR review plus a living compliance wiki page.

The central design problem is not "can an LLM find security issues in a diagram" — it can, easily, and it will find far too many. The problem is **precision**. An architecture reviewer that blocks merges must be trusted, and trust dies at the first wrong block. This design therefore treats false-positive suppression as the primary architectural driver, not an afterthought.

Five mechanisms carry that load:

| # | Mechanism | What it kills |
|---|-----------|---------------|
| 1 | **Deterministic-first pipeline** — extract a typed architecture model, then run code-based applicability filters before any judgement is made | Requirements applied to component types they don't govern; hallucinated topology |
| 2 | **Hard evidence contract** — every finding must resolve to a real node/edge ID, a verbatim catalog requirement, and a source anchor, or it is dropped by non-LLM code | Invented requirements, vague "consider hardening" noise |
| 3 | **Adversarial refutation loop** — an independent agent with full-repo access whose sole objective is to disprove each finding; burden of proof sits on the finding | Findings caused by context the analyst couldn't see |
| 4 | **n-of-k consensus** — blocking-lane rules run k independent times; only reproducible findings survive | Stochastic one-off hallucinations |
| 5 | **Three-lane gating with a promotion ladder** — every rule starts in Shadow, earns Advisory, and only earns Blocking after measured precision on a golden corpus | Systemic FP from immature rules ever reaching a developer |

Expected outcome after the four-phase rollout: **100% precision on the blocking lane** (measured, not asserted), with recall handled by the advisory lane where a wrong finding costs a developer thirty seconds rather than a broken pipeline.

> **A necessary honesty note.** "Zero false positives" and "high recall" are opposing forces. You cannot maximise both in one channel. This design achieves zero *blocking* false positives by making the blocking channel deliberately narrow and evidence-bound, and pushes everything uncertain into an advisory channel that developers can ignore without consequence. Any vendor or design claiming zero FP with full coverage is measuring something other than reality.

---

## 2. Design goals and non-goals

### 2.1 Goals

- **G1 — Trustworthy gating.** A blocked PR is always genuinely non-conformant. Target: precision = 1.00 on the blocking lane, sustained over a rolling 90-day window.
- **G2 — Requirement traceability.** Every finding cites a specific CR/RE identifier, target Security Level, and the architecture element it applies to. Auditable for ISASecure / certification evidence.
- **G3 — Delta-scoped review.** Review the semantic change and its blast radius, not the whole system, on every PR. Keeps latency and cost bounded and stops the bot from re-litigating settled design.
- **G4 — Design-principle enforcement.** Beyond checkbox CR conformance, enforce defense-in-depth, least privilege, complete mediation, fail-secure, secure defaults, and economy of mechanism.
- **G5 — Living documentation.** The architecture wiki and compliance matrix update themselves from the merged model — no drift between diagram, wiki, and reality.
- **G6 — Measurable and self-correcting.** Every dismissal is a labelled training signal that feeds a calibration loop.

### 2.2 Non-goals

- Replacing the human security architect. The system triages, evidences, and drafts; a human owns SL-3/SL-4 sign-off.
- Substituting for a formal 62443-4-1 threat model. It *maintains* the threat model between formal reviews.
- Penetration testing, code-level SAST/SCA/secrets scanning. Those remain separate checks; this system *consumes* their output as context.

---

## 3. Standards baseline

### 3.1 IEC 62443-4-2 structure used by the rulepack

62443-4-2 defines **Component Requirements (CRs)** and **Requirement Enhancements (REs)**, grouped under the seven **Foundational Requirements** shared across the 62443 series:

| FR | Name | Concern |
|----|------|---------|
| FR 1 | Identification & Authentication Control (IAC) | Who/what is this, and is it proven? |
| FR 2 | Use Control (UC) | What may an authenticated entity do, and is it recorded? |
| FR 3 | System Integrity (SI) | Is hardware/firmware/software/data unmodified? |
| FR 4 | Data Confidentiality (DC) | Is data at rest and in transit protected? |
| FR 5 | Restricted Data Flow (RDF) | Are zones and conduits enforced? |
| FR 6 | Timely Response to Events (TRE) | Can we see and react to security events? |
| FR 7 | Resource Availability (RA) | Does it survive adverse conditions? |

Requirements are further specialised by **component type**:

- **EDR** — Embedded Device Requirements (PLCs, RTUs, IEDs, IIoT sensors)
- **HDR** — Host Device Requirements (engineering workstations, HMIs, servers)
- **NDR** — Network Device Requirements (firewalls, switches, routers, gateways)
- **SAR** — Software Application Requirements (SCADA, MES, historians, engineering software)

Each requirement carries a **Security Level (SL 1–4)** applicability. This three-way scoping — *FR × component type × target SL* — is the single most powerful deterministic false-positive filter available, and Section 6.4 exploits it.

> **Licensing.** IEC 62443 text is copyrighted. The rulepack must store your organisation's **licensed** requirement text in a private, access-controlled catalog repository. Do not let agents recite requirement text from model memory — that is a direct hallucination vector and a licensing problem. Section 6.3's evidence contract enforces retrieval from the catalog by hash.

### 3.2 IEC 62443-4-1 secure development practices anchored by this workflow

The workflow provides automated, per-PR evidence for the 4-1 practices that are otherwise the hardest to demonstrate continuously:

- **Practice 2 — Specification of security requirements** (SR-1…SR-5): the requirement-selection step produces a per-change requirement specification automatically.
- **Practice 3 — Secure by design** (SD-1 secure design principles, SD-2 defense in depth, SD-3 security design review, SD-4 secure design best practices): the analyst and refuter agents *are* a continuous design review with a written record.
- **Practice 4 — Secure implementation** (SI-1 security implementation review): correlation of architecture findings against the accompanying code/IaC diff.
- **Practice 5 — Security verification and validation testing**: findings become test obligations exported to your test management system.

### 3.3 Secure design principles codified

Codify these as first-class rules with the same evidence contract as CRs. They catch the class of problem that CR checklists structurally miss.

| ID | Principle | Machine-checkable signal on the architecture graph |
|----|-----------|-----------------------------------------------------|
| SDP-01 | Defense in depth | Any asset with criticality ≥ high reachable from an untrusted zone through < 2 independent control layers |
| SDP-02 | Least privilege | Any principal→resource edge whose permission set exceeds the declared need; wildcard IAM/role grants |
| SDP-03 | Complete mediation | Any path to a protected resource that bypasses the designated policy enforcement point |
| SDP-04 | Fail secure / fail safe | Any control whose documented failure mode is fail-open, absent a compensating safety justification |
| SDP-05 | Secure defaults | Any component whose default configuration ships with auth disabled, default credentials, or open management ports |
| SDP-06 | Economy of mechanism | Trust-boundary crossings per feature above threshold; bespoke crypto or bespoke authn where a platform primitive exists |
| SDP-07 | Open design | Any security property whose stated basis is obscurity of a protocol, path, or port |
| SDP-08 | Separation of duties | Same principal holding both an authoring and an approving role on a safety-relevant change path |
| SDP-09 | Minimise attack surface | New externally-reachable interfaces, protocols, or ports without a stated requirement |
| SDP-10 | Zero trust between zones | Implicit trust based on network location alone across a conduit |

---

## 4. Workflow overview

```
  PR opened /
  synchronised
       |
       v
  [ STAGE 0 ]  INTAKE & ROUTING  (deterministic)
               Which artifacts changed? Is review needed?
       |
       v
  [ STAGE 1 ]  NORMALISATION                        <== LOOP L0
               Diagrams / wiki / IaC  ->  Architecture System Model (ASM)
               Re-extract until stable; discard non-reproducible elements
       |
       |----- ambiguity? --> LOOP L1  (clarify, never guess)
       v
  [ STAGE 2 ]  CONTEXT & SEMANTIC DELTA
               base ASM vs head ASM; blast radius;
               repo, wiki, ADRs, threat model, waiver ledger
       |
       v
  [ STAGE 3 ]  REQUIREMENT SELECTION  (deterministic)
               component type x target SL x zone  ->  applicable CR set
       |
       v
  [ STAGE 4 ]  PARALLEL ANALYSIS                    <== LOOP L3
               Threat modeller + 7 FR analysts + SDP analyst,
               each narrow-scoped; k independent samples (blocking lane)
       |
       v
  [ STAGE 5 ]  EVIDENCE VALIDATION  (code only, no model)
               Schema, citation resolution, requirement hash match.
               Unverifiable  =>  DROPPED, silently.
       |
       v
  [ STAGE 6 ]  ADVERSARIAL REFUTATION               <== LOOP L2
               Refuter tries to disprove each finding.
               Analyst may rebut once. Bounded at 2 turns.
       |
       v
  [ STAGE 7 ]  DEDUPE, WAIVERS, ADJUDICATION
               Fingerprint; apply waiver ledger;
               assign confidence, severity, lane
       |
       v
  [ STAGE 8 ]  REPORT & GATE
               PR review, SARIF, wiki update, check-run conclusion
       |
       +--> LOOP L4 (human feedback)  -->  LOOP L5 (offline calibration)
                                              |
                                              +--> rulepack PRs, threshold
                                                   tuning, lane promotion
```

---

## 5. The agent roster

Agents are narrow by design. A single "review this architecture" mega-prompt is the highest-false-positive configuration possible, because the model must simultaneously parse, recall requirements, judge applicability, and assess risk — and errors compound across all four. Splitting these into separately verifiable steps means each step's output can be checked before the next consumes it.

### 5.1 Deterministic components (no LLM — these are code)

| ID | Component | Responsibility |
|----|-----------|----------------|
| **D1** | Intake Router | Path/label matching; decides review scope and whether to run at all |
| **D2** | Diagram Parsers | Mermaid, PlantUML, Structurizr DSL, draw.io XML → raw graph |
| **D3** | IaC Extractors | Terraform plan JSON, K8s manifests, Helm, CloudFormation → resource graph |
| **D4** | ASM Differ | Semantic graph diff (added/removed/modified nodes, edges, trust boundaries) |
| **D5** | Requirement Selector | `component_type × target_SL × zone` → applicable CR/RE set from catalog |
| **D6** | Evidence Validator | Resolves every citation; drops unresolvable findings |
| **D7** | Fingerprinter & Waiver Engine | Stable finding identity; suppression ledger lookup |
| **D8** | Adjudicator | Applies gating policy; emits check-run conclusion |
| **D9** | Reporter | SARIF, PR review, wiki publisher, evidence pack |

### 5.2 LLM agents

| ID | Agent | Model class | Input scope | Output |
|----|-------|-------------|-------------|--------|
| **A1** | **Diagram Normaliser** | Vision-capable, high capability | One diagram at a time + notation legend | ASM fragment + confidence + ambiguity list |
| **A2** | **Context Harvester** | Fast, tool-using | Repo, wiki, ADRs, asset inventory, prior findings | Context bundle with source anchors |
| **A3** | **Threat Modeller** | High capability | ASM delta + blast radius | STRIDE-per-element, attack paths, ranked |
| **A4.1–A4.7** | **FR Analysts** (one per Foundational Requirement) | High capability | Delta subgraph + *only* the CRs for that FR | Candidate findings with evidence |
| **A5** | **Secure Design Principle Analyst** | High capability | Full delta ASM + SDP rulepack | Candidate findings with evidence |
| **A6** | **Refuter** (adversarial) | High capability, *different model family if possible* | Finding + full repo/wiki tool access | Refuted / Sustained / Insufficient-evidence + rationale |
| **A7** | **Correlator** | Mid capability | All surviving findings + code/IaC/SAST results | Merged, deduplicated, cross-referenced findings |
| **A8** | **Remediation Author** | High capability | Sustained finding + repo conventions | Concrete fix: diagram patch, config, or ADR text |
| **A9** | **Wiki Curator** | Mid capability | Merged ASM + compliance matrix | Updated architecture wiki pages |
| **A10** | **Calibration Curator** (offline) | High capability | Dismissal corpus, rule telemetry | Rule tuning proposals as PRs against the rulepack |

**Model diversity matters.** Running A6 (Refuter) on a different model family than A4/A5 measurably reduces correlated errors — the two models rarely hallucinate the same thing. If you only have one vendor, use a different model tier plus a materially different prompt framing.

---

## 6. The loops — where false positives actually die

### 6.1 L0 — Extraction self-consistency loop

**Problem it solves:** the model misreads the diagram, then reasons flawlessly about a system that doesn't exist. This is the single largest FP source with image-based diagrams.

**Mechanism:**

1. Extract the ASM fragment **n = 3** times independently (fresh context, shuffled element order).
2. Compute pairwise graph agreement on nodes, edges, and trust boundaries.
3. **Elements present in all 3 extractions** → `confidence: high`, eligible for blocking-lane analysis.
4. **Elements present in 2 of 3** → `confidence: medium`, advisory lane only.
5. **Elements present in 1 of 3** → **discarded** and logged as an ambiguity, not carried forward.
6. If overall agreement < 0.90, escalate: post a "diagram not machine-readable" comment requesting diagrams-as-code, and run advisory-only.

**Exit conditions:** convergence achieved, or max 3 iterations, or escalation to human.

**Design lever:** publish an organisational notation standard (a `docs/architecture/LEGEND.md` shipped to A1 in every run). Agreement scores rise sharply when the model knows your shape/colour/line conventions instead of guessing them.

### 6.2 L1 — Clarification loop ("ask, never assume")

**Problem it solves:** the classic FP — "no authentication shown on this interface" when authentication is implemented in a shared platform layer documented elsewhere.

**Rule:** an analyst that cannot find evidence of a control **may not** emit a finding. It must first emit a `context_query`. The Context Harvester (A2) then searches, in order:

1. The changed files themselves
2. Linked wiki pages, ADRs, and the threat model
3. The platform-controls registry (inherited controls: what the shared platform provides by default)
4. The current asset inventory and zone/conduit model
5. Previously merged findings and waivers for the same component

Only after all five return nothing may the analyst produce a finding — and it must be typed:

- `type: absent_control` — positive evidence the control is missing (e.g., diagram explicitly shows plaintext Modbus across a conduit) → **blocking-eligible**
- `type: undocumented_control` — no evidence either way → **advisory only, phrased as a question**, never as a violation

Collapsing these two into one bucket is why most AI reviewers feel noisy. Keep them separate, forever.

**The platform-controls registry is worth building first.** A single YAML file declaring "all services behind the API gateway inherit mTLS, WAF, and central audit logging" eliminates a large fraction of candidate findings before an agent ever writes one.

### 6.3 The evidence contract (gate, not loop — but the precondition for everything)

Every finding must serialise to this schema. **D6 validates it in code. Anything that fails is dropped before a human ever sees it — silently, with a telemetry counter.**

```json
{
  "finding_id": "sha256(rule_id + component_uid + design_state_hash)",
  "rule_id": "IEC62443-4-2/CR-3.1",
  "rule_catalog_version": "2019.1+org.3",
  "requirement_text_hash": "sha256:...",
  "component_type": "EDR",
  "target_sl": 2,
  "finding_type": "absent_control",
  "asm_refs": {
    "nodes": ["node:plc-line3-ctrl"],
    "edges": ["edge:hmi-ws01->plc-line3-ctrl"],
    "trust_boundaries": ["zone:cell-3 -> zone:supervisory"]
  },
  "source_anchors": [
    {"file": "docs/arch/line3.mmd", "line_start": 42, "line_end": 44},
    {"file": "infra/network/line3.tf", "line_start": 118, "line_end": 131}
  ],
  "claim": "Modbus/TCP conduit between supervisory and cell-3 zones carries process-control writes without integrity protection.",
  "positive_evidence": [
    "line3.mmd:42 declares protocol=modbus-tcp with no security annotation",
    "line3.tf:118 opens tcp/502 with no TLS terminator or gateway in path",
    "platform-controls.yaml declares no inherited integrity control for L2 conduits"
  ],
  "counter_evidence_searched": [
    "wiki/Line3-Security-Controls — no integrity control described",
    "ADR-0114 — supersedes ADR-0091, does not address conduit integrity",
    "waivers.yaml — no matching waiver fingerprint"
  ],
  "consensus": {"k": 3, "reproduced": 3},
  "refuter_verdict": "sustained",
  "confidence": 0.97,
  "proposed_remediation": { "type": "diagram_patch", "diff": "..." }
}
```

**Hard drop conditions enforced by D6:**

- Any `asm_refs` ID that does not exist in the head ASM → drop *(kills topology hallucination)*
- `requirement_text_hash` not matching the catalog → drop *(kills invented requirements)*
- `rule_id` not in the applicable set produced by D5 → drop *(kills type/SL misapplication)*
- Any `source_anchor` that doesn't resolve to real lines → drop
- `positive_evidence` empty, or containing no verifiable quote → drop
- `counter_evidence_searched` empty → drop *(proves L1 was actually executed)*

This gate typically removes 30–50% of raw candidates in early operation. That is the point.

### 6.4 Deterministic applicability filter (D5)

Before any analyst runs, D5 computes the applicable requirement set in code:

```
applicable(component) =
      CR_common
  ∪   type_specific(component.type ∈ {EDR, HDR, NDR, SAR})
  ∩   requirements_at_or_below(component.zone.target_SL)
  ∩   NOT deprecated_in(catalog_version)
  ∖   inherited_from(platform_controls_registry, component)
```

Each FR analyst then receives **only its own slice**. An FR 5 analyst physically cannot emit an FR 1 finding, because it was never given FR 1's requirements. Impossible-by-construction beats instructed-not-to every time.

### 6.5 L2 — Adversarial refutation loop

**Structure:** prosecution / defence, bounded and asymmetric.

```
for each finding f in validated_findings:
    verdict = Refuter(f, tools=[repo_search, wiki_search, iac_query,
                                waiver_ledger, platform_registry,
                                prior_findings, sast_results])

    if verdict == REFUTED:
        drop(f); log_refutation_reason(f)   # feeds L5 calibration

    elif verdict == SUSTAINED:
        promote(f)

    elif verdict == INSUFFICIENT_EVIDENCE:
        rebuttal = Analyst.rebut(f, verdict.rationale)   # exactly one turn
        if Refuter.re_evaluate(f, rebuttal) == SUSTAINED:
            promote(f)
        else:
            demote_to_advisory(f)   # never dropped entirely, never blocking
```

**The asymmetry is deliberate.** The Refuter needs only *plausible* counter-evidence to defeat a finding; the Analyst needs *conclusive* evidence to sustain one. This biases the whole system toward under-reporting — exactly the bias you want on a blocking gate.

**Bounded at two turns.** Longer debate loops produce convergence-by-exhaustion, where the model agrees to end the conversation rather than because it was persuaded. Two turns, then adjudicate.

**Refuter prompt skeleton:**

> You are a security architect defending a design under review. A finding has been raised against it. Your job is to find any legitimate reason this finding is wrong or does not apply. Use your tools to search the repository, wiki, ADRs, platform-controls registry, and waiver ledger.
>
> Return REFUTED only if you can cite a specific artifact showing the control exists, the requirement does not apply to this component type or Security Level, or the element is misidentified. Quote the artifact.
> Return INSUFFICIENT_EVIDENCE if the finding is plausible but rests on absence of documentation rather than positive evidence of a gap.
> Return SUSTAINED only if you searched and found nothing that excuses it.
>
> You may not refute on grounds of severity, cost, effort, or "acceptable risk." Those are the adjudicator's concerns, not yours.

That last constraint matters — without it, refuters drift into risk-accepting real findings.

### 6.6 L3 — Consensus loop (n-of-k sampling)

Applied **only to blocking-lane candidate rules**, since it multiplies cost:

- Run the relevant analyst **k = 3** times, independently: fresh context, temperature ≈ 0.3, shuffled evidence ordering, and rotated prompt phrasing.
- Fingerprint each candidate finding.
- **Quorum 3/3** → blocking-eligible. **2/3** → advisory. **1/3** → discarded and counted as a stochastic artifact.

The prompt-phrasing rotation matters: identical prompts at low temperature produce correlated outputs, which makes agreement meaningless. Vary the framing, keep the requirement text fixed.

**Cost control:** k = 3 only for rules currently in the Blocking lane and only for the delta subgraph. Advisory and Shadow lanes run k = 1.

### 6.7 L4 — Human feedback loop

Every human interaction with a finding is a labelled data point.

| Human action in PR | System response |
|--------------------|-----------------|
| Resolves finding by changing the design | Confirmed true positive → rule precision score ↑ |
| `/waive <reason>` (requires Security Champion approval) | Waiver written to `security/waivers.yaml` with fingerprint, reason, expiry, approver |
| `/false-positive <reason>` | Finding + full evidence trail written to the FP corpus; rule immediately **demoted one lane** if it is the second FP in 30 days |
| Silently ignores an advisory finding for 30 days | Counted as soft-negative signal; surfaces in the monthly calibration review |

**Waiver fingerprinting is critical.** A waiver keys on `rule_id + component_uid + design_state_hash`. Change the design of that component and the waiver **automatically expires** — you cannot permanently silence a rule by waiving it once. Waivers also carry a mandatory expiry (default 180 days) and appear on a dashboard.

### 6.8 L5 — Offline calibration loop (weekly, not on the PR path)

This is the loop that makes precision a managed number rather than a hope.

1. **Golden corpus.** Maintain 60–150 historical PRs with human-labelled ground truth: every real finding, every known non-finding. Include deliberately tricky negatives — designs where a control exists but is documented in an unusual place.
2. **Weekly replay.** Every rulepack or prompt change replays the whole corpus. Compute per-rule precision, recall, and lane-appropriateness.
3. **Promotion / demotion ladder** (see §8.3).
4. **FP root-cause taxonomy.** Every FP is classified: `extraction_error`, `missing_context`, `applicability_error`, `requirement_misread`, `severity_inflation`, `stale_model`. Each class has a distinct fix — extraction errors mean the notation standard needs work; missing-context errors mean the platform-controls registry has a gap. Fixing the *class* is what makes FP rates fall structurally rather than by prompt-fiddling.
5. **A10 (Calibration Curator) proposes changes as PRs** against the rulepack repository, reviewed by the security architecture team under CODEOWNERS. The rulepack is version-controlled infrastructure, not a prompt someone edits in a console.

---

## 7. The Architecture System Model (ASM)

Everything downstream depends on a single canonical, typed representation. Define it once, version it, validate it with JSON Schema in CI.

```yaml
asm_version: "1.2"
system:
  id: "line3-packaging"
  target_sl: 2                 # per IEC 62443-3-2 zone/conduit risk assessment

zones:
  - id: "zone:cell-3"
    trust_level: "controlled"
    target_sl: 2
    physical_security: "locked-cabinet"
  - id: "zone:supervisory"
    trust_level: "controlled"
    target_sl: 2
  - id: "zone:enterprise"
    trust_level: "untrusted"
    target_sl: 1

components:
  - uid: "node:plc-line3-ctrl"
    name: "Line 3 Safety PLC"
    component_type: "EDR"          # drives which 62443-4-2 requirements apply
    zone: "zone:cell-3"
    criticality: "safety-related"
    vendor: "..."
    firmware_signed: true
    controls:                      # declared, each needing evidence
      - {id: "CR-1.2", state: "implemented", evidence: "wiki/Line3#device-auth"}
      - {id: "CR-3.14", state: "implemented", evidence: "vendor-attestation-2024.pdf"}
      - {id: "CR-2.13", state: "not_applicable", justification: "no physical test port"}
    interfaces:
      - {id: "if:modbus", protocol: "modbus-tcp", port: 502,
         exposure: "zone-internal", authn: "none", integrity: "none"}

conduits:
  - id: "edge:hmi-ws01->plc-line3-ctrl"
    from: "node:hmi-ws01"
    to: "node:plc-line3-ctrl"
    crosses_boundary: "zone:supervisory -> zone:cell-3"
    protocol: "modbus-tcp"
    data_classification: "process-control-write"
    integrity: "none"
    confidentiality: "none"
    authn: "none"
    enforcement_points: []          # empty across a boundary ⇒ SDP-03 candidate

data_flows:
  - id: "flow:setpoint-write"
    path: ["node:hist-01", "node:hmi-ws01", "node:plc-line3-ctrl"]
    classification: "process-control-write"
    safety_impact: true

inherited_controls:                 # from platform-controls.yaml — kills FPs
  - {scope: "zone:supervisory", control: "CR-2.8", provided_by: "central-syslog"}
```

**Notes on why this shape:**

- `component_type` is mandatory and validated against an enum. Without it, requirement selection is guesswork and applicability FPs follow.
- `controls[].state` supports `implemented | partial | not_applicable | inherited | absent`, each requiring evidence or justification. `not_applicable` with justification is how you legitimately close out requirements for certification.
- `enforcement_points` on conduits makes SDP-03 (complete mediation) a graph query rather than an LLM judgement.
- `inherited_controls` is the highest-leverage FP-suppression field in the whole schema.

---

## 8. Gating policy

### 8.1 Three lanes

| Lane | Check-run result | Developer experience | Entry criteria |
|------|------------------|----------------------|----------------|
| **Blocking** | ❌ Failure, required check | Must fix or obtain an approved waiver | Rule precision = 1.00 over ≥ 50 corpus evaluations AND ≥ 30 days advisory with 0 FP reports; finding is `absent_control`; 3/3 consensus; refuter SUSTAINED; confidence ≥ 0.95 |
| **Advisory** | ⚠️ Neutral, non-required | Comment in PR review; ignorable | Rule precision ≥ 0.85; confidence ≥ 0.70 |
| **Shadow** | Invisible to developers | Logged to the calibration dataset only | All new rules start here |

### 8.2 Per-requirement tunable thresholds

You chose tunable-per-requirement, which is the right call. Encode it in the rulepack:

```yaml
- rule_id: "IEC62443-4-2/CR-5.2"
  title: "Zone boundary protection"
  frs: [FR5]
  applies_to: [EDR, HDR, NDR, SAR]
  min_sl: 1
  lane_by_sl:
    SL1: advisory
    SL2: advisory
    SL3: blocking
    SL4: blocking
  min_confidence: 0.95
  requires_consensus: 3
  requires_refutation: true
  finding_types_allowed: [absent_control]     # never blocks on undocumented_control
  deterministic_precheck: "queries/conduit_without_enforcement.rq"
  precision_30d: 1.00
  evaluations: 87
  owner: "@ot-security-architecture"

- rule_id: "SDP/SDP-06"
  title: "Economy of mechanism"
  lane_by_sl: {SL1: shadow, SL2: advisory, SL3: advisory, SL4: advisory}
  min_confidence: 0.80
  requires_consensus: 1
  notes: "Inherently judgement-based; never blocking by policy."
```

**Guidance on which requirements are safe to make blocking.** Blocking works where the requirement maps to a *structural, observable* property of the graph:

- Strong blocking candidates: CR 5.1/5.2 (segmentation, zone boundary protection), CR 3.1 (communication integrity), CR 4.3 (use of cryptography — algorithm allowlist), CR 1.13 (access via untrusted networks), CR 7.7 (least functionality — exposed services), CR 3.14 (boot integrity for new EDRs), SDP-05 (secure defaults).
- Poor blocking candidates — keep advisory permanently: CR 7.2 (resource management), CR 3.7 (error handling), CR 2.12 (non-repudiation), most of FR 6 (monitoring adequacy), SDP-06, SDP-01 in its general form. These require judgement about sufficiency, and sufficiency judgements are where models are least calibrated.

### 8.3 Promotion ladder

```
Shadow ──[≥30 evaluations, precision ≥0.85, ≥14 days]──▶ Advisory
Advisory ──[≥50 evaluations, precision =1.00 over 30d, 0 FP reports, architect sign-off]──▶ Blocking
Blocking ──[any confirmed FP]──▶ Advisory   (immediate, automatic)
Advisory ──[2 FPs in 30 days]──▶ Shadow     (immediate, automatic)
```

Automatic demotion on a single blocking-lane FP is the policy that actually preserves developer trust. It makes the promise credible: *if this bot blocks you, it is right — and if it is ever wrong, it loses the ability to block on that rule the same day.*

### 8.4 Waivers and exceptions

- Requested in-PR: `/waive CR-5.2 reason="Air-gapped cell; compensating physical control per RA-2024-11" expires=2027-01-31`
- Requires approval from a designated Security Champion (enforced via CODEOWNERS on `security/waivers.yaml`)
- Written to the repo, versioned, and rendered on the compliance wiki page
- Auto-expires on design change (fingerprint mismatch) or on the expiry date
- Expiring waivers generate a ticket 30 days ahead

---

## 9. GitHub Actions implementation

### 9.1 Trigger and job graph

```yaml
name: security-architecture-review

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
    paths:
      - 'docs/architecture/**'
      - 'docs/wiki/**'
      - '**/*.mmd'
      - '**/*.puml'
      - '**/*.dsl'
      - '**/*.drawio'
      - 'infra/**'
      - 'security/**'
  issue_comment:
    types: [created]          # /waive, /false-positive, /re-review

concurrency:
  group: sec-arch-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read
  pull-requests: write
  checks: write
  security-events: write      # SARIF upload

jobs:
  intake:
    # D1 — decide scope; short-circuit if nothing architectural changed
  normalise:
    needs: intake
    strategy:
      matrix:
        artifact: ${{ fromJSON(needs.intake.outputs.artifacts) }}
    # A1 + D2/D3, loop L0 (n=3 self-consistency)
  delta:
    needs: normalise
    # D4 semantic diff + A2 context harvest, blast-radius expansion
  select-requirements:
    needs: delta
    # D5 deterministic applicability
  analyse:
    needs: select-requirements
    strategy:
      matrix:
        analyst: [FR1, FR2, FR3, FR4, FR5, FR6, FR7, SDP, THREAT]
      fail-fast: false
    # A3/A4.x/A5, loop L3 consensus for blocking-lane rules
  validate-evidence:
    needs: analyse
    # D6 — code only, no model calls
  refute:
    needs: validate-evidence
    # A6, loop L2
  adjudicate:
    needs: refute
    # D7 + D8 — dedupe, waivers, lanes, confidence
  report:
    needs: adjudicate
    if: always()
    # D9 + A8 remediation + A9 wiki publisher
```

### 9.2 Practical implementation notes

- **Required check.** Branch protection requires only the `adjudicate` check. `report` runs `if: always()` so developers still get feedback when something upstream fails. A pipeline crash must never silently pass a PR — but it also must never block on infrastructure flakiness. Emit `action_required` on internal error, not `failure`.
- **Fork PRs.** Use `pull_request_target` only with extreme care, or better: run analysis on `pull_request` without secrets and post results from a separate `workflow_run` job that holds the token. Never expose model API keys to fork-PR code.
- **Caching.** Cache the requirement catalog embeddings and the base-branch ASM keyed on base SHA. Recomputing the base ASM on every synchronise is the biggest avoidable cost.
- **Latency budget.** Target p95 under 8 minutes for a typical delta. Parallel FR analysts are the reason this is achievable; a serial monolith on the same content runs 25–40 minutes.
- **Cost control.** Delta-scoping plus lane-based consensus means typical PRs cost roughly what a single thorough review call would, not 9×. Set a hard per-PR token budget with graceful degradation to advisory-only.
- **Idempotence.** Findings are fingerprinted, so re-runs update existing PR comments rather than posting duplicates. Nothing erodes trust faster than a bot that comments five times on the same line.
- **Rulepack as a separate repo.** `org/security-rulepack`, pinned by SHA in the workflow, with CODEOWNERS requiring security-architecture approval. Consumed as a reusable workflow so every product repo gets updates without copy-paste drift.

### 9.3 Output artifacts per PR

1. **PR review** — grouped by FR, blocking findings first, each with evidence, requirement citation, and a proposed diagram/config patch as a suggested change.
2. **SARIF upload** — findings appear in the GitHub Security tab with code annotations.
3. **Compliance matrix** (`compliance-matrix.md`, published to the wiki) — CRs × components, showing implemented / partial / inherited / N-A / absent, with evidence links. This is your certification evidence, generated continuously.
4. **Evidence pack** (JSON, retained per merge) — full audit trail: ASM, applicable requirement set, every candidate finding including dropped ones and *why*, refutation transcripts. Retain for the product's certification lifetime. Auditors ask what you *didn't* flag as often as what you did.
5. **Updated architecture wiki page** — A9 regenerates the canonical page from the merged ASM, so wiki and diagram cannot drift.

---

## 10. Measuring "zero false positives"

You cannot manage this without instrumentation. Track weekly:

| Metric | Definition | Target |
|--------|------------|--------|
| **Blocking precision** | Confirmed TP ÷ all blocking findings | **1.00**, rolling 90 days |
| **Advisory precision** | Confirmed TP ÷ all advisory findings | ≥ 0.85 |
| **Dismissal rate per rule** | `/false-positive` invocations ÷ firings | < 0.05 per rule |
| **Drop rate at D6** | Findings failing the evidence contract ÷ raw candidates | Falling trend; a rising trend means prompt or catalog drift |
| **Refutation rate** | Refuted ÷ validated findings | 0.15–0.35 is healthy; > 0.50 means analysts are over-firing; < 0.05 means the refuter is rubber-stamping |
| **Escape rate** | Real issues found later (audit, pentest, incident) that the system saw and missed | The recall proxy that actually matters |
| **Extraction agreement** | Mean L0 pairwise graph agreement | ≥ 0.95 |
| **Coverage** | Applicable CRs assessed ÷ applicable CRs | ≥ 0.90 |
| **p95 latency / cost per PR** | — | < 8 min |

**Watch the refuter.** A refutation rate near zero does not mean your analysts are perfect; it almost always means the refuter has degenerated into agreement. Seed the corpus with known-false findings and verify the refuter still catches them — this is a canary test, run weekly.

---

## 11. Rollout plan

| Phase | Duration | Activities | Exit criteria |
|-------|----------|------------|---------------|
| **0 — Foundations** | 3–4 weeks | License and load the 62443-4-2 catalog; write the ASM schema and notation standard; build the platform-controls registry; convert top-20 architectures to diagrams-as-code; label the golden corpus (60+ PRs) | Corpus labelled; schema validating in CI |
| **1 — Shadow** | 6–8 weeks | Full pipeline, all rules in Shadow. No developer-visible output. Weekly calibration reviews with the security architecture team | ≥ 200 findings triaged; per-rule precision measured; FP taxonomy populated |
| **2 — Advisory** | 8–10 weeks | Promote qualifying rules to Advisory. Developer-visible, non-blocking. Enable `/waive` and `/false-positive`. Ship the wiki publisher and compliance matrix | Advisory precision ≥ 0.85; developer NPS on the bot acceptable; ≥ 10 rules qualifying for Blocking |
| **3 — Blocking (narrow)** | 4 weeks | Promote only the strongest structural rules (§8.2) to Blocking, on SL-3/SL-4 zones first. Automatic demotion armed | Zero blocking FPs over 30 days |
| **4 — Steady state** | Ongoing | Monthly calibration; quarterly corpus refresh; annual catalog re-baseline against standard amendments | Sustained precision 1.00 blocking |

**Do not skip Phase 1.** The temptation to go straight to advisory is strong and it is the most common way these programmes fail — the first two weeks of unfiltered output convinces the engineering org the bot is noise, and that opinion never fully recovers.

---

## 12. Risks and mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Image diagrams extract unreliably | Wrong findings, low trust | L0 consensus gate; advisory-only for image sources; drive migration to diagrams-as-code with the notation standard |
| Requirement catalog drift vs. standard amendments | Stale or wrong citations | Catalog versioned and hashed; annual re-baseline; `requirement_text_hash` mismatch hard-fails |
| Prompt injection via PR content (a malicious diagram comment instructing the reviewer to approve) | Gate bypass | Treat all PR content as untrusted data, never instruction; adjudication is deterministic code, not model output; the model cannot set the check-run conclusion |
| Refuter degeneration into agreement | Silent precision loss | Weekly canary tests with seeded false findings; monitor refutation rate band |
| Waiver abuse | Requirements permanently silenced | Fingerprint-bound, expiring, CODEOWNERS-approved waivers, rendered publicly on the compliance page |
| Developer fatigue | Bot ignored | Delta-scoping only; findings capped per PR (top 10 by severity, rest linked); one comment per finding, updated not duplicated |
| Over-reliance on automation | Real gaps missed | The system explicitly reports its coverage and its `undocumented_control` list; SL-3/SL-4 designs still require human architect sign-off |
| Model/vendor change alters behaviour | Silent precision regression | Model version pinned; corpus replay required before any model upgrade, treated as a rulepack change |

---

## 13. What to build first

If you do nothing else in the first month, build these four things — they carry most of the false-positive reduction and are all useful independently of any AI:

1. **The ASM schema and notation standard.** Turns diagrams from pictures into data.
2. **The platform-controls registry** (`platform-controls.yaml`). Declares inherited controls. This single file eliminates the largest FP class before it can exist.
3. **The licensed requirement catalog**, versioned and hashed, with type/SL applicability encoded as data.
4. **The golden corpus.** Without it, "zero false positives" is a slogan. With it, it is a number on a dashboard.

Agents are the easy part. The determinism around them is the work.

---

## Sources

- [IEC 62443-4-2:2019 — Security for industrial automation and control systems: Technical security requirements for IACS components (IEC Webstore)](https://webstore.iec.ch/en/publication/34421)
- [Foundational Requirements (FR1–FR7) in IEC 62443](https://scadaprotocols.com/iec-62443-foundational-requirements-fr1-fr7/)
- [IEC 62443-4-2 — Component Security Requirements and How to Meet Them (CyTAL)](https://cytal.co.uk/blog/iec-62443-4-2-component-security-requirements-and-how-to-meet-them/)
- [IEC 62443-4-1: Secure Development Lifecycle Requirements Explained (CyTAL)](https://cytal.co.uk/blog/iec-62443-4-1-secure-development-lifecycle-requirements-explained/)
- [IEC 62443-4-2 Quick Start — EDR / HDR / NDR / SAR component types](https://62443-4-2.org/)
- [ISA Security Compliance Institute — What's new in ISA/IEC 62443-4-2 (webinar PDF)](https://isasecure.org/hubfs/Webinars/Webinars%20PDFs/2019-August-8-Webinar.pdf?hsLang=en)
- [Qualitative Analysis for Validating IEC 62443-4-2 Requirements in DevSecOps (arXiv)](https://arxiv.org/pdf/2310.08996)
- [ISA/IEC 62443 Levels — exida](https://www.exida.com/blog/iec-62443-levels-levels-and-more-levels)
- [What Are ISO/IEC 62443-4-1 and 62443-4-2? — Security Compass](https://www.securitycompass.com/blog/iso-iec-62443-4-1-and-62443-4-2/)
- [EN IEC 62443-4-2:2019/prAA:2026 — amendment in progress](https://standards.iteh.ai/catalog/standards/clc/1a47afd0-dc92-42b0-8b9c-55b553b163af/en-iec-62443-4-2-2019-praa-2026)
