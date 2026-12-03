# Address GitHub Issues

A Codex plugin that packages the Address GitHub Issues skill. It inventories and
triages issues, orders dependencies, and implements each issue or approved group.
All modes isolate mutating work in dedicated Git worktrees, while strictly
read-only steps (preflight, triaging, debugging) may run directly on the trunk
branch (`main`). By default, delivery uses rebase-merged pull requests; optional
flags deliver local fast-forwards to `main` or uncommitted changes in a dedicated
worktree.

## Install from GitHub

Install with:

```bash
codex plugin marketplace add https://github.com/mrnateriver/skill-address-github-issues
codex plugin add address-github-issues@address-github-issues
```

Use a Codex CLI version that supports `codex plugin` (local installation tested
with version 0.153.4). Restart Codex after installation to load the skill.

## Use

Open Codex in the target GitHub repository. To process a snapshot of all open
issues, invoke:

```text
$address-github-issues
```

To process one issue, supply its number, `#number`, or full GitHub issue URL:

```text
$address-github-issues 123
```

Only one explicit issue argument is supported. In single-issue mode, referenced
dependencies are inspected but remain outside implementation scope.

To fetch and process only open issues carrying a specific exact label (via
`--label` or in the invocation prompt):

```text
$address-github-issues --label bug
```

Issues that do not carry that exact, case-sensitive label are filtered out
(referenced non-matching issues may still be inspected for blocker context), and
all remaining processing rules apply unchanged. A label filter cannot be
combined with an explicit issue target or multiple labels.

Issues labeled `human`, `needs-human`, `requires-human`, or otherwise indicating
that human involvement is required are skipped and reported. Issues that depend
on an unresolved skipped issue remain blocked.

Any images linked or embedded in issue bodies or comments are also fetched and
analyzed during triage, investigation, planning, and verification.

### Delivery modes

```text
$address-github-issues [issue-number-or-url | --label <label>] [--no-pr] [--no-commit] [--push] [--simple] [--batch-testing] [--effort max|xhigh|high|medium|low] [--model top|high|middle|low]
```

| Mode | Workspace | Commits | Remote delivery |
|---|---|---|---|
| Default | Fresh branch and worktree per issue or approved group | Yes | Push (after every commit with `--push`), PR, checks, rebase-merge, issue closure |
| `--no-pr` | Fresh branch and worktree per issue or approved group | One per validated issue or approved group; fast-forward local `main` | None (or push `main` to `origin/main` after each effort with `--push`) |
| `--no-commit` | Dedicated fresh branch and worktree for the entire run | None; all changes accumulate in one changeset | None (cannot combine with `--push`) |

For example, prepare all open issues as uncommitted changes, commit one issue
locally, or integrate and push `main` without creating a PR:

```text
$address-github-issues --no-commit
$address-github-issues 123 --no-pr
$address-github-issues 123 --no-pr --push
```

Flags may precede or follow the target argument. `--no-commit` implies `--no-pr`
and takes precedence if both are supplied. `--push` pushes changes to `origin`
after every commit: in `--no-pr` mode, it pushes `main` to `origin/main` after
each effort is fast-forwarded into local `main` (without creating PRs or running
PR-only checks); in PR mode, it pushes to the effort's feature branch after
every commit (effectively a no-op when only one commit is made before the
standard PR push, while pushing immediately after any additional or CI-fix
commit). Flags without an issue or label select all open issues; unknown flags,
multiple labels, multiple issue targets, combining a label filter with an
explicit issue target, combining `--push` with `--no-commit`, or invalid/repeated
`--batch-testing` syntax are rejected.

`--simple` starts every step directly in the current agent's existing session:
preflight, inventory, triage, investigation, implementation, verification, and
delivery. It spawns no subagents, including a root or coordinator wrapper, and
works with every delivery mode. Mutating work still happens in dedicated Git
worktrees, with the same exception allowing strictly read-only steps (preflight,
triaging, debugging) on the trunk branch (`main`).
It keeps the current session's model and reasoning effort; `--model` and
`--effort` are validated but do not reconfigure the session, and this is reported
when those flags are supplied. For example:

```text
$address-github-issues 123 --simple --no-pr
```

`--batch-testing` speeds up execution in resource-constrained environments
where there are not enough resources to run even two test suites in parallel. It
works with every scope, delivery mode, `--push`, `--simple`, `--effort`, and
`--model`:

- **Unit tests and static code checks** (linters, formatters, type-checkers,
  build/syntax checks) still run after each effort change, serialized across
  parallel coordinators so two test suites never run concurrently.
- **Resource-heavy and time-consuming tests** (E2E tests, integration tests,
  testcontainers, browser tests, Playwright, and other tests that launch
  additional processes or infrastructure) run **only once at the very end**
  after all efforts finish (holding final `main`/PR integration, `--push` to
  `origin/main`, issue closure, and effort worktree cleanup, and retaining
  previous effort coordinators until the final batch passes; dependent efforts
  branch from validated prerequisite branches).
- If that final batch run identifies any defects, the workflow spawns **one
  single transient triaging subagent** to determine which **previous
  coordinator(s)** own the fixes and routes the fixes back to them (each
  applying fixes in its worktree, re-running unit tests and static code checks,
  and re-running the heavy batch test once, within the cumulative five-cycle
  limit per effort). In `--simple`, the current session performs the final batch
  run, defect triage, and fixes directly without subagents.

For example:

```text
$address-github-issues --no-pr --batch-testing
```

In the standard workflow, `--effort` overrides the reasoning effort for every
subagent (`low` < `medium` < `high` < `xhigh` < `max`). When the resolved
provider-tier entry defines an explicit reasoning-effort cap, any `--effort`
value (as well as any role default) above that cap is clamped down to the capped
value. After applying any tier policy cap, an explicitly user-supplied `--effort`
must be supported by an eligible model; if unsupported, or if `--effort` is
missing, invalid, or repeated, the run fails rather than silently changing the
user's request.

In the standard workflow, `--model` overrides the model-family tier for every
subagent, including preflight and shared triage, and takes precedence over
labels and automatic fallbacks.
Accepted values are `top`, `high`, `middle`, and `low`. Because `--model` is
explicitly specified by the user, an unavailable or incompatible explicit tier
blocks the run rather than falling back, and invalid, missing, or repeated
values are rejected before GitHub access. By contrast, when tiers, model
families, or reasoning efforts are resolved automatically and do not match
harness reality, the workflow logs a mild warning and continues with
available-range clamping and best-effort fallbacks. For example:

```text
$address-github-issues 123 --model high --effort high --no-pr
```

### Provider model tiers

Model-family tiers map to the active AI provider's latest available model family
rather than specific numeric model versions:

| Tier | OpenAI | Google Gemini |
|---|---|---|
| `top` | GPT Astra (latest) | Gemini Carbon (latest; reasoning effort capped at `high`) |
| `high` | GPT Sol (latest) | Gemini Neon (latest; reasoning effort capped at `xhigh`) |
| `middle` | GPT Terra (latest) | Gemini Hydrogen (latest; reasoning effort capped at `xhigh`) |
| `low` | GPT Luna (latest) | Gemini Hydrogen (latest; reasoning effort capped at `high`) |

When a provider-tier entry specifies a reasoning-effort cap (such as Google
Gemini `top` capped at `high`), every subagent's target reasoning
effort—whether from its role default or `--effort`—is clamped to
`min(target_effort, cap)` on `low` < `medium` < `high` < `xhigh` < `max`. When
no explicit cap is defined for the selected entry, no policy cap applies.

If the resolved model family does not support an automatically resolved
reasoning effort, the effort is automatically clamped into that model's
available range (for example, `xhigh` clamps down to `high` when a model only
supports `high`–`medium`–`low`, and `low` clamps up to `medium` when a model
only supports `medium`), logging a mild warning and continuing. The workflow
fails on invalid or unsupported model/effort settings only when explicitly
specified by the user.

Every mode requires dedicated worktrees for all mutating work—implementation,
fixes, edits, and any validation, setup, or reproduction that modifies repository
files or Git state—preserving pre-existing edits in the invoking checkout. As an
exception, any strictly read-only step (such as preflight, triaging, research,
planning, and read-only debugging) may be performed directly on the trunk branch
(`main`) without creating a worktree, provided it leaves repository files, Git
state, and pre-existing edits untouched. Both default and `--no-pr` modes make a
best effort to group compatible issues together and run independent efforts in
parallel, each in its own branch and worktree. Grouped efforts may verify and
test all member issues in a single combined verification and test run rather than
running separate per-issue runs. Issues are not serialized solely because they
require browser tests on the same port or otherwise use a singleton testing
entity; instead, the workflow isolates per-worktree test resources when feasible,
serializes only the contested test step while keeping implementation parallel, or
groups compatible issues together. Under `--batch-testing`, resource-heavy and
time-consuming suites are deferred to the single final batch run, and per-effort
test-suite runs serialize across parallel coordinators so two test suites never
run in parallel.
Before delivery, agents serialize integration across concurrent agents and runs,
rebase onto the latest local `main`, resolve conflicts, rerun applicable checks,
and fast-forward `main` with `--ff-only` (pushing `main` to `origin/main` when
`--push` is supplied). No merge commits are created on `main`. Dependent efforts
start from `main` after their prerequisites are integrated (or branch from
validated prerequisite branches when `--batch-testing` holds integration until
the final batch passes). Once changes are merged into local `main` (and pushed
when `--push` is supplied) in `--no-pr` mode, any worktrees created as part of
the workflow are unregistered and fully deleted along with all contents on disk;
default PR mode and `--no-commit` retain their worktrees (though any temporary
combined batch-test worktree is removed once `--batch-testing` completes).

`--no-commit` keeps efforts sequential in one dedicated run worktree, where later
issues can use earlier validated changes. It leaves those changes uncommitted
and does not update `main`. If an attempted effort exhausts its fix attempts in
either reduced mode, implementation stops with earlier work and unfinished
changes preserved. Reduced modes without `--push` leave GitHub issues open and
report local validation separately from omitted PR-only checks and delivery
steps; `--no-pr --push` pushes integrated `main` commits to `origin/main` while
still omitting PR-only checks and PR delivery.

Both workflows exercise required tooling before implementation. Unexpected setup,
dependency, test infrastructure, formatting, or reporting failures must be fixed
in one grouped recovery round per effort, outside the five substantive correction
cycles shared across local checks, batch-test defect fixes, and CI. Separate
heavyweight cycles for routine tooling repairs are forbidden; unresolved tooling
after that round blocks delivery.

## Requirements

- Git and authenticated GitHub read access (for example, GitHub CLI via
  `gh auth login`). Default mode additionally requires permission to push
  branches, create pull requests, rebase-merge them, and close issues;
  `--no-pr --push` requires permission to push `main` to `origin/main`.
- For the standard workflow, an agent harness supporting subagent delegation.
  Roles default to `xhigh` for analytical and verification work and `medium` for
  coordinators, implementation, and corrective edits unless `--effort` overrides
  them, applying any explicit provider-tier cap first and automatically clamping
  non-user-specified efforts into the resolved model's available effort range
  with a mild warning when needed.
  At the start of each effort, honor `--model` if supplied (blocking if
  unavailable). Otherwise prefer the `top` tier if any member issue has an
  exact, case-sensitive `top` label, or resolve through `high` → `middle` →
  `low`, mapped to the active provider's latest corresponding model family—using
  best-effort fallbacks with a mild warning if automatically resolved tiers or
  families do not match harness reality, and failing only on invalid or
  unsupported user-specified values.
  Every role and subflow in that effort retains its selected tier, model
  family, and effort rules, including tooling recovery and CI fixes. Preflight
  and shared triage honor `--model` or use the `high` → `middle` → `low`
  fallback chain. Delegates propagate the resolved tier, family, caps, and
  warnings and report selection source, evidence, fallback/clamping reasons,
  models, and effective reasoning efforts. The `top` tier is never an automatic
  upward or default fallback. Simple mode uses the current session without
  delegation or model selection.
- A target repository with an `origin` remote and local `main` as the worktree
  base in every mode. Default mode requires a clean local `main` that can be
  safely fast-forwarded to `origin/main`, with required checks and branch
  protections permitting rebase merging. `--no-pr` requires a clean checkout
  holding local `main` for fast-forward integration; without `--push`, it does
  not require local `main` to match `origin/main`, whereas `--no-pr --push`
  requires `main` not to diverge from `origin/main`. `--no-commit` never
  updates `main`. Pre-existing edits remain in their original checkout; they are
  not copied into run worktrees.
- The tools and environment needed to verify the target repository's artifacts.
  In the standard workflow, before issue inventory and processing, a preflight delegate
  determines verification steps from repository instructions, CI, manifests,
  scripts, documentation, and artifact types. Its report guides baseline checks
  and final verification, with effort-specific refinements during planning.
  Checks may be automated or explicit manual reviews. Missing automated tests
  alone are not a blocker, but unavailable required checks or an inability to
  establish meaningful verification must be reported. In simple mode the current
  agent determines these verification steps directly.

The [skill](plugins/address-github-issues/skills/address-github-issues/SKILL.md)
and [workflow](plugins/address-github-issues/skills/address-github-issues/references/workflow.md)
define issue processing, standard-workflow delegation, and bounded retries.

The standard workflow requires a harness supporting subagent delegation and
the resolved model-family tier. `--effort` changes subagent reasoning effort
independently of the tier and model family selected for an effort. Simple mode
runs in the current session without these delegation requirements.
