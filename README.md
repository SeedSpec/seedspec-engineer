# SeedSpec Engineer

SeedSpec Engineer is a reusable agent Skill for implementing or adapting
software from a SeedSpec Protocol 0.6 package. It supplies a seven-gate
engineering control loop with risk-based depth and `seedspec check`.

The package remains the product authority. This Skill does not add product
requirements or act as an independent evaluator.

## What it controls

The Skill guides an implementing agent to:

- read `SPEC.md` and selected project state before choosing architecture;
- map declared success criteria to implementation and falsification;
- preserve authority and trust boundaries;
- protect state and effects under failure, retry, and concurrency;
- exercise real operational surfaces;
- run `seedspec check` and produce distinguishing verification;
- challenge the realized change;
- make an evidence-bounded readiness claim that cannot certify verification.

## Repository layout

- `SKILL.md` contains the core instructions and reference routing.
- `references/` contains the detailed gate contracts.
- `agents/openai.yaml` contains agent interface metadata.
- `seedspec.yaml` lists the files to copy and the default 0.6 applicability.
- `tests/` validates the package structure and identity.

## Use the Skill

Load this repository as a Skill in a compatible agent environment. Invoke it
by name:

```text
Use $seedspec-engineer to implement this SeedSpec.
```

The agent reads `SKILL.md` first. It opens the linked references when each gate
requires them.

## Add the Skill to a SeedSpec package

Copy the files listed in `seedspec.yaml` into the consuming package and
declare a context module (use `format: { id: dev.seedspec.skill, version: "1" }`
for Protocol 0.6 packages, then run `seedspec install` to bridge modules into
skill-capable harnesses).

```text
context-modules/seedspec-engineer/
├── SKILL.md
├── LICENSE
├── agents/
└── references/
```

Declare the module in the package `SPEC.md` frontmatter or root
`seedspec.yaml`:

```yaml
context_modules:
  - id: seedspec-engineer
    type: skill
    description: Implement this package with risk-based engineering gates and seedspec check.
    path: context-modules/seedspec-engineer/SKILL.md
    format:
      id: dev.seedspec.skill
      version: "1"
    applies_to:
      stages: [implementation]
```

The default applicability is implementation work. Narrow it with
`capabilities` or `success_criteria` when the skill should apply only to part
of the package.

Do not write project state, working records, or check evidence into the
package. Those belong in the implementation workspace, typically under
`.seedspec/`.

## Validate this repository

Install Node.js 20 or later. Then run:

```sh
npm run check
```

## License

Apache-2.0. See `LICENSE`.
