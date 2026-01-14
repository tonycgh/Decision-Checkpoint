# DecisionCheckpoint

DecisionCheckpoint is an API-first control point that sits between intent and execution in automated systems.

It evaluates the context and semantic risk of high-impact actions and returns one of three outcomes:

- allow — proceed automatically
- review — pause and require human approval
- block — do not proceed

DecisionCheckpoint does not decide what to do.
It decides when humans must decide.

---

## What it is

- A synchronous API used in execution paths
- A decision gate for high-impact or irreversible actions
- A control plane for automation, agents, and pipelines

## What it is not

- A governance dashboard
- A workflow engine
- A model wrapper or AI agent
- A UI-heavy platform

DecisionCheckpoint is infrastructure.

---

## Mental model

Intent → DecisionCheckpoint → Execute / Pause / Block

DecisionCheckpoint is called before an action executes.
The caller is responsible for enforcing the response.

---

## Where it fits

Typical synchronous call sites include:

- CI/CD pipelines (pre-deploy checks)
- AI agent tool execution
- Backend services before sensitive operations
- Approval or escalation workflows

---

## Example use case: CI/CD deployment gate

An automated pipeline wants to deploy to production.
Before proceeding, it calls DecisionCheckpoint with contextual metadata.

### Request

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
```
### Call the API

```bash
curl -X POST https://api.decisioncheckpoint.com/v1/decision/check \
  -H "Content-Type: application/json" \
  -d @payload.json
```

### Example response

```json
{
  "decision": "review",
  "risk_score": 78,
  "confidence": 0.86,
  "reason": "High blast radius combined with low reversibility",
  "policy": "prod_deployments_v1"
}

```

### Policy model (illustrative)

```bash
id: prod_deployments_v1
rules:
  - when:
      environment: production
      reversibility: low
    decision: review
```

### GitHub Actions example (simplified)

```bash
jobs:
  decision-check:
    runs-on: ubuntu-latest
    steps:
      - name: Decision Checkpoint
        shell: bash
        run: |
          RESPONSE=$(curl -s -X POST https://api.decisioncheckpoint.com/v1/decision/check \
            -H "Content-Type: application/json" \
            -d @payload.json)

          DECISION=$(echo "$RESPONSE" | jq -r '.decision')

          if [ "$DECISION" = "block" ]; then
            echo "Deployment blocked by DecisionCheckpoint"
            exit 1
          fi

```
