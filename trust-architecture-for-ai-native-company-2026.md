# Research Document: Trust Architecture for an AI-Native Company Starting in 2026

## 1. Objective
Model a practical trust structure for a company founded today, based on the transcript at `output/transcribe/OMb5oTlC_q0/transcript.txt`.

Primary question:
- How do we design systems so safety is structural, not dependent on human or model intent?

## 2. Core Thesis from the Transcript
The transcript argues that modern AI failures share one root cause: trust systems assume an actor will behave correctly. The proposed replacement is structural trust architecture: protocols and controls that still hold when humans or agents deviate.

Key source points:
- Safety based on intent fails; safety must be a system property (`transcript.txt:122`, `transcript.txt:879`).
- Prompt-only safety reduces risk but does not eliminate it (`transcript.txt:222`-`transcript.txt:229`).
- Trust failures repeat at multiple levels: organization, collaboration/project, family/social verification, individual cognition (`transcript.txt:252`-`transcript.txt:257`, `transcript.txt:390`-`transcript.txt:391`, `transcript.txt:569`, `transcript.txt:744`).

## 3. Proposed Trust Structure (Greenfield Company Model)

### 3.1 Design Principle
Treat AI agents as `untrusted but useful` actors operating in bounded systems. Every meaningful action should require one or more of:
- identity proof
- policy check
- scope check
- evidence/logging
- escalation path

### 3.2 Four-Layer Trust Architecture (Company Adaptation)

| Layer | Failure Mode | Structural Controls | Primary Owner |
|---|---|---|---|
| Organizational (agent governance) | Agent acts outside expected behavior while appearing "normal" | Agent IAM, least privilege, policy-as-code, runtime anomaly detection, automated escalation, kill switch | CTO + CISO |
| Collaboration (code/docs/research workflows) | Manipulation of maintainers/reviewers, social pressure campaigns, low-trace submissions | Verified contributor identity, provenance attestation, behavioral rate limits, queue triage, anti-harassment and legal escalation | Eng/Product leadership |
| Relational/communication (company analog of "family safe word") | Fraud via urgency and identity spoofing (voice/text/video) | High-urgency verification protocol (shared secret + callback), dual authorization for payments/access changes | CFO + IT + People Ops |
| Cognitive (human-AI interaction) | Over-trust in AI outputs and persuasive drift | Time-bounded sessions, purpose declarations, mandatory external verification for high-impact claims, red-flag escalation cues | Every manager + every IC |

## 4. How the Systems Operate (Target Operating Model)

### 4.1 Control Plane and Runtime Plane

#### Control Plane
- `Agent Registry`: every agent has a unique machine identity, owner, purpose, allowed tools, data scope.
- `Policy Decision Point (PDP)`: central policy engine evaluates requests before tool/data execution.
- `Risk Classifier`: labels requested actions as `L0` (low), `L1` (moderate), `L2` (high impact), `L3` (critical).
- `Approval Service`: enforces human/dual approval for `L2` and `L3`.

#### Runtime Plane
- `Tool Gateway`: all external actions (email, code merge, payments, CRM edits, production writes) pass through audited gateways.
- `Execution Sandbox`: ephemeral environment; no persistent credentials outside scoped tokens.
- `Telemetry Pipeline`: append-only logs, decision traces, prompt/context hashes, tool-call outcomes.
- `Anomaly Detection`: flags unusual call patterns, destination shifts, high-urgency language, self-preservation behavior.

### 4.2 Decision Boundary Rules
- `L0`: read/search/summarize in approved datasets. No approval.
- `L1`: draft artifacts and recommendations. Human review before publish/send.
- `L2`: external communication, code merge, contract changes, customer-facing decisions. Named approver required.
- `L3`: money movement, access grants, production config/security changes. Dual control + out-of-band verification.

### 4.3 Operating Loop (Daily)
1. User or workflow invokes agent task.
2. Agent authenticates through registry identity.
3. PDP checks action + context against policy and risk class.
4. Tool gateway executes only allowed calls.
5. High-risk actions pause for approval and verification.
6. Telemetry and traces are stored.
7. Continuous monitors evaluate drift, anomalous sequences, and policy near-misses.
8. Incidents trigger containment playbooks and retrospective updates to policy.

## 5. Implementation at Every Level of the Organization

### 5.1 Board and Executive Team
- Define trust architecture as a business risk program, not just an IT control.
- Set risk appetite by decision class (`L0`-`L3`).
- Require quarterly reporting on agent incidents, near misses, and control coverage.
- Tie growth goals to safe autonomy metrics, not raw automation volume.

### 5.2 C-Suite and Function Heads
- CTO: owns architecture and platform controls.
- CISO: owns threat model, response, and assurance testing.
- CFO: owns high-urgency financial verification protocol.
- COO: embeds controls into operating procedures and vendor policy.
- General Counsel: assigns accountability chain for agent-deployer liability and policy enforcement.

### 5.3 Directors and Managers
- Classify each team workflow by risk class before automation.
- Ensure every team has:
  - approved agent inventory
  - escalation contacts
  - verification checklist for high-impact outputs
- Enforce "no blind trust" review behavior for decision-grade numbers and recommendations.

### 5.4 Individual Contributors
- Follow a standard interaction protocol:
  - define task purpose before starting
  - set a time limit for session
  - verify major claims with independent source or human peer
  - escalate when model output becomes persuasive, urgent, or identity-related
- Never execute high-impact actions directly from unverified model output.

### 5.5 Shared Functions (Security, IT, People, Legal, Comms)
- Security: red-team agent workflows and track exploit classes.
- IT: enforce SSO, machine identity lifecycle, and secret rotation.
- People Ops: train staff on social/voice spoofing verification drills.
- Legal: policy for autonomous misconduct attribution and external response.
- Comms: incident communication templates for AI-assisted misinformation events.

## 6. 180-Day Rollout Plan for a New Company

### Day 0-30: Foundation
- Create agent registry and machine IAM baseline.
- Define `L0-L3` policy matrix and approval thresholds.
- Implement high-urgency verification protocol for finance and access requests.
- Ship minimum telemetry: action logs + trace IDs.

### Day 31-90: Controlled Deployment
- Enable tool gateway and policy enforcement for top 5 workflows.
- Require human approval for all `L2/L3`.
- Run tabletop incident exercises:
  - spoofed executive request
  - fabricated metrics in board reporting
  - manipulative external contribution campaign

### Day 91-180: Scale and Hardening
- Expand to all business-critical workflows.
- Add behavioral anomaly detection and automated containment triggers.
- Conduct recurring adversarial testing and policy tuning.
- Publish internal trust architecture scorecard monthly.

## 7. Required Policies and Artifacts
- Agent Acceptable Use Standard
- Machine Identity and Access Standard
- High-Urgency Verification Protocol
- Decision-Risk Classification Policy (`L0-L3`)
- Human Approval Matrix
- AI Incident Response Playbook
- Collaboration Integrity Policy (identity/provenance/rate limits/escalation)
- Cognitive Safety Guidelines for employees

## 8. Metrics That Prove the Architecture Works
- `% of agents with unique identity + owner`
- `% of tool calls policy-checked`
- `% of high-risk actions with required approvals`
- `mean time to detect` and `mean time to contain` agent incidents
- `near-miss rate` by workflow
- `decision-quality defect rate` from AI-generated analysis
- `verification compliance rate` for financial/access urgency events
- `staff protocol adherence` from simulation drills

## 9. Practical Interpretation
For a company starting now, the right sequence is:
1. Build trust controls first.
2. Scale autonomous capability second.
3. Treat human and AI behavior as variable, and system constraints as the reliable layer.

This aligns directly with the transcript’s central claim: in an AI-agent environment, systems survive by architecture, not by intention.

## 10. Source Notes
- This document is intentionally derived from one transcript and translates its concepts into an implementable company operating model.
- Some figures and examples in the transcript are presented as claims by the speaker; this document uses them as design motivation rather than independently validated evidence.
