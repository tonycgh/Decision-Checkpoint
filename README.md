# DecisionCheckpoint

**Semantic risk & delegation checks for high-impact actions**

DecisionCheckpoint is a small, API-first service that helps systems decide **when an action should proceed automatically and when a human must be involved**.

It is designed for environments where automation (including AI) is increasing, but mistakes are costly, irreversible, or hard to explain after the fact.

---

## What DecisionCheckpoint does

Before a high-impact action is executed, DecisionCheckpoint evaluates its **context**, applies **policy**, and returns a clear recommendation:

- **allow** – proceed automatically  
- **review** – pause and require human approval  
- **block** – do not proceed  

Every decision includes a human-readable explanation suitable for review or audit.

DecisionCheckpoint does **not** decide *what* to do.  
It decides **when humans must decide**.

---

## What this is not

- ❌ Not an AI governance dashboard  
- ❌ Not a model wrapper or prompt tool  
- ❌ Not a replacement for human judgment  
- ❌ Not a “single pane of glass” platform  

DecisionCheckpoint is infrastructure.  
It integrates into existing workflows and execution paths.

---

## Where it fits

DecisionCheckpoint sits **between intent and execution**:


Typical integration points include:

- CI/CD pipelines (pre-deploy checks)
- AI agent tool execution
- Backend services before sensitive operations
- Approval and escalation workflows

The API is called synchronously, and execution systems act on the response.

---

## Why this exists

Most organizations already gate risky actions using:

- manual approvals
- Slack messages
- tribal knowledge
- brittle rules
- post-incident audits

These approaches do not scale with automation or AI.

DecisionCheckpoint replaces implicit, inconsistent judgment with a **consistent, explainable decision checkpoint** that:

- uses existing context (no new forms)
- applies explicit, versioned policy
- produces an auditable record automatically

---

## Example use case: CI/CD

Before deploying to production:

1. A pipeline sends contextual metadata to DecisionCheckpoint
2. DecisionCheckpoint evaluates semantic risk and policy
3. The pipeline gates execution based on the response

Result:
- low-risk changes flow automatically
- high-risk changes pause for review
- every decision is logged with rationale

---

## API overview (v1)

### `POST /decision/check`

**Request (example)**

```json
{
  "action": "deploy_service",
  "environment": "production",
  "actor": "ai_agent",
  "system": "payments",
  "reversibility": "low",
  "context": {
    "change_summary": "Updated fraud scoring thresholds",
    "customer_impact": "external"
  }
}


{
  "decision": "require_review",
  "risk_score": 78,
  "confidence": 0.86,
  "reason": "High blast radius combined with low reversibility",
  "policy": "prod_deployments_v1"
}
