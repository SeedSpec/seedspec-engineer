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
- `seedspec.yaml` declares CLI import files and applicability defaults.
- `tests/` validates the package structure and identity.

## Use the Skill

Load this repository as a Skill package in a compatible agent environment.
Invoke it by name:

```text
Use $seedspec-engineer to implement this SeedSpec.
```

The agent reads `SKILL.md` first. It opens the linked references when each gate
requires them.

## Add the Skill to a SeedSpec package

The SeedSpec CLI reads `seedspec.yaml` when it imports this repository. The
repository defaults restrict the Skill to implementation work performed by an
implementing agent.

```sh
seedspec context add path/to/package \
  --skill https://github.com/SeedSpec/seedspec-engineer
```

The command prints a plan. Add `--write` to copy the declared Skill files and
write the resolved context-module declaration into the package.

## Validate the package

Install Node.js 20 or later. Then run:

```sh
npm run check
```

## License

Apache-2.0. See `LICENSE`.
