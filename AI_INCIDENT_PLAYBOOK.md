# AI Incident Response Playbook Template

## Purpose
Provide a repeatable response process for AI-related incidents, including autonomous misbehavior, model output failures, spoofing events, and policy bypasses.

## Incident Severity

| Severity | Description | Example |
|---|---|---|
| `SEV1` | Critical business, security, legal, or safety impact in progress | Unauthorized funds movement, critical access compromise |
| `SEV2` | High impact with potential expansion | External misinformation sent, production decision corruption |
| `SEV3` | Contained issue with limited blast radius | Policy violation caught before execution |
| `SEV4` | Near miss or control weakness with no direct harm | Missing logging, approval path gap found in drill |

## Trigger Conditions
Declare an AI incident immediately when any of the following occur:
- attempted or successful policy bypass
- anomalous autonomous tool-call behavior
- unauthorized data access or exfiltration
- urgency/identity spoofing request related to access or payment
- repeated fabricated decision-grade outputs in operational workflows
- suspicious self-preservation behavior in agent execution

## Response Roles
- `Incident Commander (IC)`: leads response and decisions.
- `Technical Lead`: executes containment and remediation.
- `Security Lead`: evidence preservation and threat analysis.
- `Business Owner`: impact assessment and operational decisions.
- `Comms Lead`: internal/external communications.
- `Legal Lead`: regulatory and legal obligations.

## Response Workflow

### 0-15 Minutes: Triage
1. Open incident ticket and assign IC.
2. Classify severity (`SEV1-SEV4`).
3. Freeze risky automations for affected workflow.
4. Preserve logs, traces, prompts, tool-call records.
5. Establish responder bridge/channel.

### 15-60 Minutes: Containment
1. Revoke/rotate affected credentials or tokens.
2. Disable impacted agents/tools using kill switch.
3. Block known malicious destinations and action patterns.
4. Enforce manual approval on all related workflows.
5. Capture timeline of first known event and blast radius.

### 1-24 Hours: Stabilization
1. Validate containment effectiveness.
2. Restore critical operations in safe/manual mode.
3. Notify required stakeholders.
4. Prepare preliminary incident report.

### 24-72 Hours: Root Cause and Corrective Actions
1. Perform root cause analysis.
2. Identify failed controls and missing controls.
3. Implement corrective controls.
4. Reclassify risk level if needed (`L0-L3`).
5. Schedule follow-up validation and simulation test.

## Communication Protocol
- Use one source of truth for status updates.
- Avoid speculation; communicate confirmed facts and next checkpoints.
- For external communication, route through Comms + Legal approval.

## Evidence Checklist
- Incident ID and timestamps
- Agent/workflow IDs
- Approval records
- Prompt/context and tool-call traces
- Security telemetry and alerts
- Data touched and external endpoints
- Containment actions executed

## Post-Incident Review Template
- What happened?
- What controls existed?
- Which controls failed, and why?
- What structural control changes were made?
- What is the owner and due date for each action?
- What metric will verify the fix?

## Drill Cadence
- `SEV1/SEV2` tabletop simulation: monthly
- Cross-functional spoofing/fraud drill: quarterly
- Full incident retrospective quality review: quarterly

## Versioning
- Version: `<VERSION>`
- Effective date: `<YYYY-MM-DD>`
- Owner: `<TEAM_OR_ROLE>`

