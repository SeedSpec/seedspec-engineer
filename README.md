# SeedSpec Engineer

SeedSpec Engineer is a reusable agent Skill for implementing or adapting
software from a SeedSpec package. It supplies a seven-gate engineering control
loop with risk-based depth and fresh verification.

The SeedSpec package remains the product authority. This Skill does not add
product requirements or act as an independent evaluator.

## What it controls

The Skill guides an implementing agent to:

- map package obligations to implementation and falsification;
- preserve authority and trust boundaries;
- protect state and effects under failure, retry, and concurrency;
- exercise real operational surfaces;
- produce distinguishing verification;
- challenge the realized change;
- make an evidence-bounded readiness claim.

## Repository layout

- `SKILL.md` contains the core instructions and reference routing.
- `references/` contains the detailed gate contracts.
- `agents/openai.yaml` contains agent interface metadata.
- `tests/` validates the package structure and identity.

## Use the Skill

Load this repository as a Skill package in a compatible agent environment.
Invoke it by name:

```text
Use $seedspec-engineer to implement this SeedSpec.
```

The agent reads `SKILL.md` first. It opens the linked references when each gate
requires them.

## Validate the package

Install Node.js 20 or later. Then run:

```sh
npm run check
```

## License

Apache-2.0. See `LICENSE`.
