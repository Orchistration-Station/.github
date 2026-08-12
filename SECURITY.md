# Security policy

Please do not open a public issue for a vulnerability that could expose credentials, private context, actor memory, execution authority, or cross-tenant data.

Until a dedicated security contact is published, repository owners should use GitHub's private vulnerability reporting facility where enabled.

## Security invariants

- A model is never the source of authority.
- Child capabilities must be a subset of explicitly delegable parent capabilities.
- Content-plane data cannot promote itself into control-plane instructions.
- Memory promotion requires provenance, scope, confidence, and an auditable decision.
- Model-generated code is untrusted until executed inside an appropriate sandbox.
- Independent evaluators receive only the information required by their evaluation contract.
