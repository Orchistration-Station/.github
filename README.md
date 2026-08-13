# Orchestration Station organisation configuration

This repository supplies the public organisation profile and default community-health files for the repositories in **Orchestration-Station**.

Start with [`profile/README.md`](profile/README.md), then continue to the canonical implementation repository: [`Orchestration-Station/station`](https://github.com/Orchestration-Station/station).

## Repository map

| Repository | Responsibility |
|---|---|
| [`station`](https://github.com/Orchestration-Station/station) | Canonical specifications, reference runtime, CLI, examples, tests, architecture decisions, and project roadmap. |
| [`.github`](.) | Organisation profile, contribution policy, governance, security policy, and shared issue templates. |

The project deliberately begins with one canonical implementation repository so specifications and runtime behaviour cannot drift unnoticed. New repositories require an architecture decision in `station` and must be added to this map in the same change.
