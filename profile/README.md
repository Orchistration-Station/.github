# Orchistration Station

**A vendor-neutral station for context-native actors, typed orchestration loops, evidence-backed character sheets, and verifiable work.**

Today’s model is only one performer inside a larger system. Orchistration Station separates the persistent actor from the model, keeps large context addressable rather than permanently pasted into attention, compiles natural-language intent into typed loop specifications, and records every meaningful action as durable evidence.

## The foundation

The project combines five ideas into one executable architecture:

1. **Context as an environment** — repositories, documents, graphs, memories, tools, and artifacts are mounted behind handles and queried deliberately.
2. **Actors are not models** — identity, authority, relationships, commitments, memory, and audit history remain stable while model providers may change.
3. **Loops are programs** — Gauntlet-style evaluator–optimizer work is one typed loop profile among several, not a magical prompt.
4. **Character sheets are contracts** — D&D-style mechanics and LARP-style relationships, boundaries, steering, and bleed become versioned runtime inputs.
5. **Quality is verified** — builders do not approve themselves; deterministic checks, independent evaluators, provenance, budgets, and human gates decide completion.

## Start here

The canonical repository is **[`station`](https://github.com/Orchistration-Station/station)**. It contains:

- the v0alpha1 Context ISA, Loop IR, and character-sheet specifications;
- a runnable Python reference runtime and CLI;
- a no-API-key Gauntlet example;
- architecture decisions and a model-development programme;
- security and governance foundations;
- tests that enforce schema integrity and documentation connectivity.

The initial objective is not to build another chatbot. It is to build the stable substrate through which any suitable model can embody a bounded actor and perform inspectable, resumable, vendor-neutral work.
