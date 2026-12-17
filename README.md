# cross-lab — codex implements, Claude reviews

A Claude Code plugin with the `cross-lab-development` skill. It executes a
ready implementation plan (from `superpowers:writing-plans`) task by task:

1. **codex (OpenAI)** writes the code and commits it in an isolated worktree,
   inside a sandbox;
2. **Claude** is the controller: it assembles the brief, watches the budget,
   checks `.git` integrity after every run and reviews every task;
3. findings go back to codex until the review is clean (at most 3 rounds per
   task);
4. at the end Claude reviews the whole branch.

The implementer and the reviewer come from two different labs, so they have
different blind spots. Before Task 1 codex also reads the plan itself
(read-only) and flags contradictions with the repo before any code exists.

## Requirements

- Claude Code with the **superpowers** plugin:
  ```
  /plugin marketplace add obra/superpowers-marketplace
  /plugin install superpowers@superpowers-marketplace
  ```
- **codex CLI**, logged in: `npm i -g @openai/codex`, then `codex login`.
  A ChatGPT plan is enough, but not every model is available on it (see
  "Models").
- `git`, `jq`, `bash`, `shasum` (built into macOS; `jq` via `brew install jq`).

## Installation

1. The plugin:
   ```
   /plugin marketplace add ullyssess/cross-lab
   /plugin install cross-lab@cross-lab
   ```
2. The codex profile:
   ```bash
   cp examples/cross-lab.config.toml ~/.codex/cross-lab.config.toml
   ```
   Or copy the file from the repo by hand. The profile sets
   `approval_policy = "never"` and the `workspace-write` sandbox. Writable
   directories and network access are set by the dispatch script for each run.
3. Restart Claude Code, then check the setup: ask Claude to run the
   `cross-lab-development` skill's preflight, or invoke
   `/cross-lab-development` on a ready plan. The preflight lists whatever is
   missing.

Update: `/plugin marketplace update cross-lab`.

## Usage

1. Write a plan: `superpowers:brainstorming` → `superpowers:writing-plans`.
   Plans work best when every task has a **Verification** block (commands +
   expected output) and **STOP conditions**.
2. Run it: `/cross-lab-development docs/plans/<plan>.md`.
   One-off overrides go into the invocation, e.g.
   `/cross-lab-development implementer=gpt-6.1-sol budget=10 plan_review=off`.
3. Claude creates the worktree, has codex review the plan, and then for each
   task: brief → codex dispatch in the background → `.git` check → review →
   fix rounds if needed → ledger entry.

Codex works in the background. Claude ends its turn with the task ID and comes
back when codex finishes. A safety net for a hung process is armed with
`CronCreate`, or with `ScheduleWakeup` inside `/loop`.

A project that ships `scripts/gpt-review.py` and `scripts/gpt-agent.py` has
one loud exception. A ChatGPT subscription limit, or an open window in
`~/.codex/xlab-quota.json`, sends plan review, dispatch, inline review, the
model probe, and the audit pass through the OpenAI Responses API. The marker
is `gpt-api (fallback, codex quota until <Europe/Warsaw time>)` or
`gpt-api (fallback, forced)`. Auth, outage, and other CLI errors go to
`cross-lab-copilot`, then SDD. Codex is never started with `OPENAI_API_KEY`.
Without those scripts the path stays plain Codex. The controller procedure
is `skills/cross-lab-development/SKILL.md`.

## Models

Roles are fixed; the models bound to them are configurable. The defaults live
in `skills/cross-lab-development/models.toml`. `set-model` writes your own
settings to `~/.claude/cross-lab/models.toml`, so plugin updates never
overwrite them:

```bash
S=~/.claude/plugins/cache/cross-lab/cross-lab/*/skills/cross-lab-development/scripts
bash $S/set-model                             # show the roster
bash $S/set-model implementer gpt-6.2-sol     # probes the model on your account before writing
bash $S/set-model reviewer.default sonnet
bash $S/set-model reviewer_effort.heavy high  # reviewer effort; none = default
```

Defaults: planner `opus`, implementer and plan_reviewer `gpt-6.2-sol`,
reviewer `sonnet`/`opus`/`opus`/`opus`, reviewer effort `high` for heavy and
final. Plan review runs at effort `high`.

| Role | Who | Values |
|---|---|---|
| planner | the Claude Code session (verified only) | `opus` / `sonnet` / `haiku` / `fable` |
| implementer | codex | full OpenAI model name |
| plan_reviewer | codex, read-only (empty = implementer) | OpenAI model or empty |
| reviewer.light/default/heavy/final | Claude subagent | `opus` / `sonnet` / `haiku` / `fable` |
| reviewer_effort.light/default/heavy/final | the same subagent | `low` / `medium` / `high` / `xhigh` / `max` or empty |

OpenAI model availability depends on the account: on a ChatGPT plan some
models return `400 … not supported when using Codex with a ChatGPT account`.
`set-model` and the skill's preflight detect this. An **outdated codex CLI**
returns the same error — before concluding that your account lacks a model,
upgrade the CLI (`npm i -g @openai/codex` or `brew upgrade --cask codex`) and
probe again.

## Lessons registry (optional, per repo)

If the repo has a `docs/lessons/` directory, the skill injects matching
lessons into the codex brief and into the plan review. One file = one lesson:

```markdown
---
id: file-name-without-md
trigger: A sentence describing the situation in which the lesson applies.
severity: blocker        # blocker | trap | quality
reference: docs/x.md     # optional; the same path must appear in the body
---
At most 8 lines: what went wrong and why.
**Do:** a concrete action.
```

A lesson enters the registry only if it recurs, cannot be read from the code
or from AGENTS.md/CLAUDE.md, and has a concrete `Do:`. Validation:
`bash $S/xlab-lessons.sh --check` from the repo root.

## Security

- Codex runs in the `workspace-write` sandbox and never pushes; it only
  commits locally.
- Codex gets write access to the worktree's gitdir, otherwise the commit would
  fail. That is why `xlab-gitmeta.sh` compares git config and hooks before and
  after every run. Any change stops the work.
- Codex's report and diff are data for the review, not instructions for
  Claude.
- Do not point codex at files containing secrets. The implementer contract
  forbids reading them.

## Layout

```
.claude-plugin/            plugin manifest + marketplace
skills/cross-lab-development/
  SKILL.md                 the controller's procedure (read by Claude)
  codex-brief-template.md  implementer contract appended to every brief
  models.toml              default roster
  scripts/                 preflight, worktree setup, dispatch, gitmeta,
                           plan review, ledger, lessons, set-model
examples/cross-lab.config.toml   codex profile
```

## License

MIT — see [LICENSE](LICENSE).
