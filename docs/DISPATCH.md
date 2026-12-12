# Dispatch

Repo-specific settings for the GitHub issue-and-PR workflow. The loop itself
lives in the `github-orchestrator` skill; keep only this repo's facts here.

## Board

-   Owner: NodeTwo
-   Project: 3
-   Repo: NodeTwo/windyprint
-   Promotion: epic
-   Waiting: #1

<!-- Optional: once the launch sign-off issue exists, name it as a list
item here, `Launch: #<n>`. Every placeholder issue (content or a value a
merged task left as a marked placeholder) is then linked so it blocks that
issue. -->

## Branches

-   Integration: dev
-   Release: main
-   Release merge: auto

## Gate

<!-- The gate below is the light local gate: the static checks and the fast
tests every task runs before every push. The heavy suites run in CI on the
push to the integration branch after each merge, and a task PR runs only
the light checks. Keep a suite here until CI runs it (in
`.github/workflows/local-checks.yml` when it is not in the managed
ci.yml); then trim it from this block. -->

<!-- Optional: list the ignored files the gate builds, which the worktree
sweep may delete with a finished worktree, as a list item under this
section, for example `Regenerable: static/js/app.js, dist/` (comma-separated,
relative to the repo root). Without it only caches, venvs and build
directories count as rebuildable. -->

```bash
# Rust checks run once the Cargo project exists (the scaffold task adds it).
if [ -f Cargo.toml ]; then
  cargo fmt --all --check
  cargo clippy --all-targets --locked -- -D warnings
  cargo test --locked
fi
```

## Labels

None

## Needs human

<!-- What only the maintainer can do or give, one bullet each, or `None`.
Start a bullet with `content:` for content or values the code only needs a
slot for (legal text, prices, a policy version): agents build those with a
marked placeholder and never park on them. Any other bullet (or one
starting `action:`) is an action or approval, such as credentials, a vendor
approval, a legal review or a real-device check, and parks a task that
cannot proceed without it. The two house categories below park in every
repo whatever this list says; they are written here so the list is
complete. -->

-   action: recurring automation (CI workflows, cron jobs, hooks, scheduled tasks);
-   action: outward-facing actions beyond the task's own branch and PR (releases, publishing, messages, production changes).
-   action: real-device check: an iPhone, iPad or Mac discovering and printing to a physical printer through windyprint on a Raspberry Pi or Linux host.
