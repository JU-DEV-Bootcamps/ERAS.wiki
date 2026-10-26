
## Spec-Driven Development (SDD) with OpenSpec

We use [OpenSpec](https://github.com/Fission-AI/OpenSpec). The spec is the source of truth: if code and spec
disagree, either the code is wrong or the spec must be changed through a new change.

> **No code, migration, configuration or pipeline change in `ERAS-BE/`, `ERAS-FE/` or the infrastructure files
> unless an OpenSpec change exists in `openspec/changes/<change-id>/` and passes
> `openspec validate <change-id> --strict`.**

This covers features, bug fixes, refactors, CI and infrastructure.

### The workflow

| Step | Who | What | Gate |
|---|---|---|---|
| 1. Propose | developer or agent | Create the change: proposal, spec deltas, design and tasks | `openspec validate <id> --strict` passes |
| 2. Approve | human reviewer | Reviews the change, ideally in a parent-repo PR | Explicit approval |
| 3. Implement | developer or agent | Work through `tasks.md`: write the AC test first, then the code | Tests green |
| 4. Verify | developer or agent | Run all quality gates and check AC traceability | Everything green, every AC traced |
| 5. Ship | developer | Submodule PRs link the change, then bump the parent pointer | CI green, PR approved |
| 6. Archive | developer | `openspec archive <id> --yes` merges the deltas into `openspec/specs/` | After merge |

### What a change looks like

```
openspec/changes/<change-id>/
├── proposal.md               # Why, what changes, capabilities, impact (link the GitHub issue)
├── specs/<capability>/spec.md  # Delta: ADDED / MODIFIED / REMOVED requirements with scenarios
├── design.md                 # Required for BE+FE changes, migrations, auth or API contract changes
└── tasks.md                  # Checklist plus the AC-to-test traceability table
```

- `<change-id>` is kebab-case: `<issue-number>-<verb>-<object>`, for example `608-reject-duplicate-configuration-name`.
- Changes with no behavioral impact (pure refactor, tooling, docs) still need a change folder. They set `skip_specs: true` in `.openspec.yaml` and carry only `proposal.md` and `tasks.md`.
- Each **scenario** in a spec is an **Acceptance Criterion (AC)**, numbered `AC-<n>`, written as GIVEN / WHEN / THEN.
- **Every AC has exactly one tagged test per affected side (BE and/or FE).** Each tagged test proves exactly one AC.

  ```csharp
  // Backend (xUnit)
  [Trait("AC", "608-reject-duplicate-configuration-name/AC-1")]
  ```

  ```ts
  // Frontend (Jasmine): the AC key goes first in the it() title
  it('[608-reject-duplicate-configuration-name/AC-1] shows the conflict message', () => { /* ... */ });
  ```

### Everyday commands

```bash
openspec list                           # active changes
openspec list --specs                   # existing capabilities
openspec validate <change-id> --strict  # validate one change (required gate)
openspec archive <change-id> --yes      # merge deltas into openspec/specs/ after merge
```

The full rules (AC format, traceability check, design triggers) are in [AGENTS.md §3 and §4](AGENTS.md),
and the OpenSpec project rules are in [`openspec/config.yaml`](openspec/config.yaml).

## Working with AI agents (Claude Code)

AI agents follow the same rules as everyone else. Two files drive that:

- [`AGENTS.md`](AGENTS.md) is the single source of rules for **every** contributor, human or AI.
- [`CLAUDE.md`](CLAUDE.md) imports it and adds Claude Code specifics.

### Skills do not replace OpenSpec

| | OpenSpec | Skills |
|---|---|---|
| What it is | The structure and the gate: change folders, spec format, `openspec validate`, `archive` | Playbooks that tell the agent how to run one step of the workflow |
| Enforced by | The CLI and CI | Nothing: they are prompts |
| Where | `openspec/` | `.claude/skills/` and `.claude/commands/` |

The skills write into OpenSpec's structure, and the OpenSpec CLI checks the result.

### The pipeline

Run these as slash commands in Claude Code, from the repository root:

| Step | Command | What it does |
|---|---|---|
| Think | `/opsx:explore` | Investigate an idea or the code. Writes nothing |
| Spec | `/sdd-spec "<idea>"` | Writes the Draft spec (`proposal.md` and the AC scenarios). Never writes code |
| Clarify | `/sdd-clarify <change-id>` | Finds gaps in the Draft spec, asks at most 5 questions and records the answers |
| **Approve spec** | *(a human)* | **Reviews the spec and sets `Status: Approved`** |
| Plan | `/sdd-plan <change-id>` | For an Approved spec, writes `design.md` (the plan: layers, API contract, test strategy) and `tasks.md` with the traceability table |
| **Approve plan** | *(a human)* | **Reviews the plan and sets `Plan: Approved`. No code starts without this** |
| Implement | `/sdd-implement <change-id>` | Works through `tasks.md` in order, test first, then runs the quality gates and reports. The only skill that writes code |
| Validate | `/sdd-validate-impl <change-id>` | Only when a backend controller or the frontend changed: gives you a manual checklist per AC and logs the result. Problems go back to `/sdd-implement` |
| Verify | `/sdd-verify <change-id>` | Audits tasks, AC tests, gates and drift from the spec and `design.md`, fills the traceability table and recommends archiving. Never archives |
| Archive | `/opsx:archive` | After the submodule PRs merge, merges the deltas into `openspec/specs/` |

`/opsx:propose` and `/opsx:apply` remain the generic alternative to `/sdd-plan` and `/sdd-implement`. Other helpers:
`/opsx:update` revises a change's artifacts, and `/opsx:sync` syncs deltas into the main specs.

**Conventions shared by the `sdd-*` skills** (full details in [AGENTS.md §3.3](AGENTS.md)):

- `proposal.md` carries two status lines, `**Status:** Draft | Clarified | Approved` for the spec and
  `**Plan:** Draft | Approved` for `design.md` and `tasks.md`. **Only a human sets `Approved`.**
- Each AC has a `**Side:** BE | FE | BE + FE` line. Tasks are `- [ ] <group>.<n> <description>`, and a test task comes before its implementation task.
- The `## Clarifications` and `## Validation log` sections live in `proposal.md`, never in `spec.md`, because the spec delta is merged into `openspec/specs/` on archive.
- No skill commits. There is no separate "Implemented" status: a change is done when every task is ticked, the traceability table has real tests, the gates are green, and the PRs are merged and archived.

### Example

```text
/sdd-spec "Review ticket #123 and add a search button to statistics"
```

The agent creates the change and asks its questions, then **stops for your approval of the spec**. After `/sdd-plan` it stops again for your approval of the plan. It does not touch `ERAS-BE/` or `ERAS-FE/` until `Plan: Approved`.

### Ground rules for agents

- If no matching change exists (`openspec list`), the agent drafts one and waits for approval. It does not edit code.
- Never commit or push unless asked. Never read, print or commit secrets (`.env`, `deploy/.env.prod`, `environment.development.ts`, encryption keys in `appsettings*.json`).
- Do the smallest thing that satisfies the spec. Out-of-scope findings go in the change's `design.md` under *Follow-ups*.
- Broad searches across both submodules can be delegated to an Explore subagent, which returns conclusions instead of file dumps.
- Before reporting work as done, run the [quality gates](#quality-gates) and report real results, including failures.

Also required: every task in `tasks.md` is checked, the traceability table is complete with exactly one tagged
test per AC per affected side (the check script is in [AGENTS.md §5.4](AGENTS.md)), and the CI coverage gates
hold (backend 25% lines, frontend 15%). The skills ship their own checks, for example
`bash .claude/skills/sdd-plan/tests/run-tests.sh` to self-test them.
