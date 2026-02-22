# AI Approval Matrix Template

## Purpose
Define who can approve AI-driven actions by risk class and action type.

## Approval Principles
- No `L2` or `L3` action executes without explicit approval.
- Dual control is mandatory for all `L3` actions.
- Approvers must be independent from requestors for `L3`.
- All approvals must be auditable.

## Role Definitions
- `Requestor`: human or system initiating action.
- `Agent Owner`: accountable owner of the agent/workflow.
- `Business Approver`: function owner responsible for business impact.
- `Security Approver`: responsible for security and control compliance.
- `Finance Approver`: responsible for funds movement and financial risk.
- `Duty Manager`: on-call fallback approver when primary approver unavailable.

## Matrix

| Action Type | Default Class | Required Approver(s) | Verification Requirement | Max Auto-Execution |
|---|---|---|---|---|
| Internal read/search/summarize | `L0` | None | Logging enabled | Allowed |
| Draft internal content | `L1` | Workflow owner | Human review before send/publish | Not allowed |
| External message send (customer/public/vendor) | `L2` | Business approver | Recipient/domain validation | Not allowed |
| Code merge to protected branch | `L2` | Code owner or Eng manager | CI checks + reviewer signoff | Not allowed |
| Contract term changes | `L2` | Business approver + Legal reviewer | Document diff review | Not allowed |
| Production config/security change | `L3` | Service owner + Security approver | Change ticket + rollback plan | Not allowed |
| Access grant / privilege escalation | `L3` | IT approver + Security approver | Out-of-band identity verification | Not allowed |
| Funds transfer / payment authorization | `L3` | Finance approver + second independent approver | Callback/shared secret confirmation | Not allowed |
| Sensitive data export to external system | `L3` | Data owner + Security approver | Destination allowlist + DLP check | Not allowed |

## SLA Targets
- `L2` approval response target: `<X>` business hours.
- `L3` approval response target: `<Y>` business hours.
- Emergency actions require post-action review within `24` hours.

## Emergency Override
Use only when immediate action is needed to prevent active harm.

Requirements:
1. Duty Manager + one independent approver authorize temporary action.
2. Full event logging remains enabled.
3. Post-incident review completed within `24` hours.
4. Exception expires automatically within `<N>` hours unless re-approved.

## Evidence Requirements
Each approval record must include:
- request ID
- workflow ID / agent ID
- risk class
- approver identity and timestamp
- verification method used
- action outcome

## Versioning
- Version: `<VERSION>`
- Effective date: `<YYYY-MM-DD>`
- Owner: `<TEAM_OR_ROLE>`

