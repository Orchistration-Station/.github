# Governance

Orchestration Station uses evidence-backed, version-controlled governance.

## Decision classes

- **Routine implementation:** normal pull request with tests.
- **Public contract change:** pull request plus an Architecture Decision Record (ADR).
- **Security or authority change:** threat-model update, explicit reviewer, and migration notes.
- **Repository creation or split:** ADR that explains ownership, versioning, dependency direction, release policy, and documentation links.
- **Model or evaluator promotion:** recorded benchmark suite, cost envelope, failure analysis, and rollback path.

## Separation of duties

An author may propose a change but must not be the sole approver of changes that expand runtime authority, alter memory promotion, weaken evaluator independence, or change security boundaries.

## Source of truth

Accepted Git commits, versioned schemas, recorded decisions, and signed releases are authoritative. Chat transcripts and model summaries may explain a decision but do not replace its durable record.
