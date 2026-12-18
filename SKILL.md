---
name: seedspec-engineer
description: Implement or adapt software from a SeedSpec Protocol 0.6 package. Read SPEC.md, apply selected project state and context modules, run seedspec check, and use risk-based engineering gates. Use when implementing a SeedSpec, realizing success criteria, or adapting an existing system to a package.
---

# SeedSpec Engineer

Treat the Protocol 0.6 package as product authority and this skill as an
engineering control loop. The skill may reject or qualify its own completion
claim; it must not rewrite packaged intent, expand the intended capability
surface, silently choose unresolved product policy, or certify verification.

## Load the 0.6 package

1. Locate root `SPEC.md`. Read its Markdown body and YAML frontmatter. Optional
   root `seedspec.yaml` is a base manifest; frontmatter has final authority.
2. Read declared `success.criteria`, `[success:<id>]` anchors, `capabilities`,
   `configuration`, `tasks`, `context_modules` (including `intent`, `skill`,
   `behavior`, `evaluation`, `policy`, `reference`, `implementation-profile`,
   and `design` modules), and `bundled_packages`.
3. Follow Protocol 0.6 precedence: the owner's current request outranks root
   `SPEC.md`, which outranks root context modules, which outrank bundled
   packages. Only an `overrides` entry in a root `intent` module overrides a
   bundled module (including `must`).
4. Read workspace project state at `.seedspec/project.yaml` when it exists:
   selected configuration values, the chosen implementation-profile module id,
   and enabled optional bundled packages. Do not write those selections into
   the package.
5. Read the selected `PROFILE.md` when a profile is selected. Unselected
   profiles are decision context, not execution instructions.
6. Run `seedspec inspect <package>` or `seedspec flatten <package>` when the
   resolved declarations are unclear. Do not fetch format URLs or execute
   package content during inspection.

Do not begin architecture while `SPEC.md` has not been read. Absence of a
common topic is not a gap when the package never introduced it.

## Establish the working record

Read [operating-semantics.md](references/operating-semantics.md) completely.
Create one `REALIZATION_GATES.md` in the implementation workspace, default
`.seedspec/REALIZATION_GATES.md` beside project state. Never write it into the
package directory that contains `SPEC.md`. Update it as work proceeds; do not
reconstruct it from memory at the end.

Record:

- the package id, version, `SPEC.md` path, and digest if known;
- selected configuration, implementation profile, and enabled bundled packages;
- each gate as `open`, `passed`, `not-applicable`, `qualified`, or `blocked`;
- material decisions and their authority;
- findings, corrective actions, and executed evidence, including `seedspec
  check` results.

A gate record proves only that the process was recorded. Never cite attendance,
a status word, a file's existence, or this skill's consultation as proof that a
behavior works.

## Classify the risk

Identify the plausible harm if the realization is wrong: incorrect behavior,
unauthorized action, lost or disclosed data, duplicated side effects, unsafe
automation, operational failure, or costly reversal. Apply deeper analysis and
stronger evidence where impact or uncertainty is material. Keep ceremony light
for reversible, low-impact work.

Escalate rather than guess when an unresolved choice changes product policy,
authority, destructive scope, compliance posture, or an irreversible
architecture decision. Continue with ordinary engineering judgment on
reversible implementation details the governing inputs intentionally leave
open.

## Pass the gates in order

### 1. Establish obligation coverage

Before selecting architecture, read
[planning-and-authority-gates.md](references/planning-and-authority-gates.md)
and pass **G1 — Obligations**. Treat declared success criteria as the
obligation list. Map each criterion, and any material capability outcome,
configuration effect, or task instruction, to an implementation boundary and a
way to falsify it.

Do not begin implementation while a material obligation is contradictory,
ownerless, or dependent on policy the agent is not authorized to invent.

### 2. Establish trust and authority

Apply **G2 — Trust and authority** from the same reference before exposing a
state-changing path or integrating an external system. Identify actors,
resources, actions, trust boundaries, identity sources, secrets, untrusted
inputs, and irreversible effects.

Do not rely on presentation code, a caller-supplied identity, hidden controls,
or a success-path test as an authority boundary.

### 3. Make state and effects safe

When the realization stores state, coordinates actors, or causes external
effects, read
[state-and-surface-gates.md](references/state-and-surface-gates.md) and pass
**G3 — State and effects**. Model allowed transitions and collision, retry,
partial-failure, recovery, and stale-state behavior in proportion to risk.

Do not declare a material invariant protected until the implementation has one
authoritative control and a realistic attempt to break it.

### 4. Make the operational surface real

Apply **G4 — Operational surface** from the same reference to every interface
used by people, agents, operators, or external systems. Exercise the primary
path through its real boundary and account for the material empty, invalid,
denied, unavailable, stale, and repeated-action states.

At authoritative boundaries, distinguish semantic validity from syntax or
parser acceptance for material structured values. Exercise a well-shaped but
invalid value whenever normalization, coercion, overflow, or ambiguous local
interpretation could silently change its meaning.

Do not substitute decorative UI, placeholder handlers, hard-coded success, or
static inspection for an operable path.

### 5. Produce distinguishing verification

Before claiming a behavior works, read
[verification-and-readiness-gates.md](references/verification-and-readiness-gates.md)
and pass **G5 — Distinguishing verification**. After material changes, run
`seedspec check <package>`. When an evaluator and workspace are configured,
include `--evaluate` and `--workspace`. Prefer evidence that would actually
fail if the obligation were broken.

Calibrate every claim to the evidence produced. Coverage without trusted
evidence is an authoring preview, not verification. Implementing-agent
evidence cannot certify a check. Trusted runner kinds are `tool`,
`independent-agent`, and `human`.

An evidence harness must distinguish unavailable capability or setup from a
behavioral assertion failure. Never downgrade an assertion failure, unexpected
exception, or wrong observed result into `qualified`, `not-run`, or a passing
environment limitation.

### 6. Challenge the realized change

Apply **G6 — Adversarial change review** after the primary implementation is
working. Review the realized behavior and changed code from the perspectives
of misuse, failure, recovery, future change, unnecessary complexity, and scope
drift. Correct supported findings and rerun affected verification, including
`seedspec check` when criteria are declared.

Do not dismiss a finding because the plan did not predict it. Do not expand
scope merely because an adjacent improvement is attractive.

### 7. Establish readiness

Apply **G7 — Readiness** last. Run the complete relevant verification from a
fresh state, including a fresh `seedspec check` after the last material
change. Reconcile the result with the obligations, selected profile, and
project state. Remove misleading scaffolding, and report unresolved risks
precisely.

Claim `ready` only when every applicable gate passed, no material open finding
invalidates the claim, and — when the package declares success criteria —
`seedspec check` reports `pass` with trusted evidence. Otherwise report
`qualified` or `blocked`, state what remains unestablished, and preserve any
useful deliverable without overclaiming it.

A normal final response is not completion. This skill's `ready` word is not
independent evaluation.

## Report the result

Return:

- the realization produced or changed;
- the gate result and material corrective actions;
- the `SPEC.md` path, selected project state, and guidance actually consulted;
- the `seedspec check` invocation and what its evidence establishes;
- unresolved limitations, qualifications, or blockers;
- material decisions attributed to package author, implementation profile, end
  user, environment, or agent judgment.

Keep independent evaluation separate. Declared `EVAL.md` modules and
caller-supplied evaluators judge the realization. This skill does not.
