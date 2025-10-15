We are creating a Decision Archictecture Document in this format. Ask me on critical decison to [make for an academic exercise] and then capture it in this format.
```yaml
decision_id: "auth-approach-2025"
date: "2025-01-15"
context: "Replace legacy session-based auth"
urgency: "high"
options:
  - name: "JWT with refresh tokens"
    effort: "3 weeks"
    risk: "medium"
    pros: ["stateless", "scalable", "mobile-ready"]
    cons: ["token management", "revocation complexity"]
  - name: "OAuth 2.0 only"
    effort: "2 weeks"
    risk: "low"
    pros: ["proven", "third-party handled"]
    cons: ["vendor dependency", "customization limits"]
decision: "JWT with refresh tokens"
rationale: "Provides control while enabling scale"
success_criteria: ["<200ms auth", "99.9% uptime", "mobile support"]
rollback_plan: "Feature flag allows instant revert to OAuth"
```