# AI Risk Classification Policy Template

## Purpose
Define a consistent method to classify AI-assisted and autonomous workflows by risk so controls, approvals, and monitoring are enforced before deployment.

## Scope
Applies to all internal and third-party AI systems used by `<ORG_NAME>`, including chat assistants, agents, automation scripts, and model-driven decision support.

## Classification Rule
Classify each workflow as `L0`, `L1`, `L2`, or `L3`.

- If multiple classes apply, use the highest class.
- If classification is uncertain, default to `L2` until reviewed.
- Any workflow can be reclassified upward based on incident history.

## Risk Classes

| Class | Description | Typical Use | Required Controls | Approval |
|---|---|---|---|---|
| `L0` | Low impact, read-only support | Search, summarize, internal brainstorming on non-sensitive data | Agent identity, logging, basic policy checks | None |
| `L1` | Moderate impact, draft output | Draft emails/docs/code suggestions, internal recommendations | `L0` controls plus human review before publish/send/merge | Workflow owner review |
| `L2` | High-impact operational action | External communications, code merges, customer-facing recommendations, contract edits | `L1` controls plus scoped permissions, anomaly alerts, named approver gate | Single named approver |
| `L3` | Critical action with material downside | Money movement, access grants, production security/config changes, regulated data actions | `L2` controls plus dual authorization, out-of-band verification, kill switch, continuous monitoring | Two independent approvers |

## Classification Criteria
Assign class using the highest triggered criterion:

1. Financial impact
- Any direct fund movement or payment authorization is `L3`.
- Material pricing/contract commitments are at least `L2`.

2. Security impact
- Access, secrets, authentication, authorization, or production security changes are `L3`.
- Security-sensitive recommendations that can alter controls are at least `L2`.

3. Data sensitivity
- Regulated, confidential, or customer-identifying data actions are at least `L2`.
- External transfer/export of sensitive data is `L3`.

4. Externality and reversibility
- Public/external actions with reputational or legal consequence are at least `L2`.
- Hard-to-reverse actions are elevated by one class.

5. Human harm and identity risk
- Identity verification, impersonation risk, emergency/urgency workflows are `L3`.

## Deployment Gate
Before enabling any workflow:
1. Classify workflow (`L0-L3`).
2. Register agent owner and business owner.
3. Map required controls from class table.
4. Validate approval path.
5. Verify logging and escalation are active.
6. Record in agent inventory.

## Reassessment Cadence
- Quarterly review for all `L2/L3` workflows.
- Immediate reassessment after any incident or near miss.
- Annual audit for all classifications.

## Evidence Required
Store the following for each classified workflow:
- classification decision and rationale
- approver name(s) and timestamp
- enabled controls checklist
- rollback/containment plan

## Versioning
- Version: `<VERSION>`
- Effective date: `<YYYY-MM-DD>`
- Owner: `<TEAM_OR_ROLE>`

