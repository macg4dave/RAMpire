# Instructions for AI agents

Read these rules before changing RAMpire. Start with the documentation
relevant to the task, not the whole repository:

- [Usage](docs/usage.md) and [reference](docs/reference.md): the user-facing contract.
- [Development](docs/development.md): workspace, architecture, build and contribution workflow.
- [Testing](docs/testing.md): required evidence, test tiers and live scenarios.
- [Roadmap](docs/roadmap.md): current work and acceptance criteria.
- [Handoff](docs/handoff.md): durable technical findings and unresolved evidence.
- [Rust standards](.github/prompts/rust.md): mandatory coding rules.

## Scope and implementation

- Inspect the existing implementation and tests before writing code. Check
  relevant open issues and pull requests when GitHub is available; disclose
  if that check could not be made.
- Make the requested change and its necessary tests and documentation.
  Mention unrelated defects separately. No opportunistic rewrites, renames,
  dependency changes or repository-wide formatting churn.
- Reuse the established workspace boundaries and helpers. Search for existing
  implementations before adding one. Keep one authoritative implementation
  of each operation, policy, protocol and validation rule.
- The CLI and TUI must use the same operation flows in `rampire-ops`.
  Do not reproduce business logic in a renderer or input handler. Any new
  automation interface must reuse those flows where applicable.
- Keep modules cohesive; split responsibilities rather than moving arbitrary
  line counts between files. No speculative framework, wrapper or fallback.
  Remove obsolete implementations when replacing them, preserving supported
  interfaces and migrations.
- Prefer one logical change per PR. Around 400 changed lines (excluding
  generated output and fixtures) is a review signal, not a hard limit.
  For larger work, explain the split and reviewable stages first; do not
  leave intermediate changes in an inconsistent state.
- Fix causes, not symptoms. Never hide a failed operation with silent retries,
  swallowed errors, made-up state or arbitrary sleeps.

## Finishing a change

- The gate passes: `cargo xtask gate local` (or `tools/build.sh check`).
  Follow the risk-based verification in [testing](docs/testing.md) as well.
- A change a user would notice has a line under `## Unreleased` in
  [CHANGELOG.md](CHANGELOG.md), and the docs that describe it say what it
  does now.
- A roadmap item that is done is taken out of the roadmap, not marked
  done. Update handoff findings when new evidence supersedes them.
- Report the exact source identity, environment, commands, observed outcomes
  and test counts (passed, failed, ignored and skipped where available).
  Never invent counts, weaken assertions, or disable tests to make a gate
  pass. Distinguish not run, blocked, skipped and failed.
- Code that passed unit tests but was never run against a real host is not
  verified on the host. A missing required check means verification is
  incomplete; report the blocker rather than declaring the change ready.

## Bugs and tests

Every bug found, by a person or by a test, gets a test that fails without
the fix, at the lowest layer that can show it ([testing](docs/testing.md)):

1. a unit test beside the code;
2. the simulated host, for commands and TUI workflows, as its coverage
   becomes available; it is still being built and missing coverage is
   recorded, not assumed;
3. the live suite, for what only a real VM shows (a guest service, the
   control channel, a restart). It makes its own `rampire-test-*` VMs on
   the designated test host.

New behaviour needs tests. Before saying a TUI or flow change works,
verify the whole user journey, including confirmation, cancellation,
failure, recovery, persisted state and refreshed display where relevant.
Use the simulated host where implemented; until then the live suite
is the workflow check. Run live checks for guest, libvirt and controller
changes and any changed flow or TUI task. A render test or mocked
completion alone is not proof that the operation works.

## Git and review

- Do not discard existing user changes. Inspect the worktree and use a
  separate branch or worktree when appropriate.
- Commit, push, open or merge PRs, publish releases and post GitHub
  comments only within the user's explicit authorisation for this task.
- Keep commits logical and describe the reason and root cause. Review
  the complete diff, including tests and docs, before calling it ready.
- For a PR, record what changed and why, exact verification, outstanding
  risks and not-tested paths, and an explicit readiness verdict. Disclose
  AI assistance (tool, exact model if known, and its role).
- Never commit secrets, site configuration, VM data or generated build
  artefacts. Change the source or generator rather than hand-editing
  generated files.

## Operating VMs and hosts

- Use the product (`rampire`) to do what it does: set up, add, change,
  restart, upgrade, remove, observe. When it can't do something a person
  would need, that is a missing feature: add it, rather than doing the job
  by hand with `virsh` or `ssh`.
- When a `rampire` command gives a wrong result, fix the command.
- Test code may create, break and delete its own `rampire-test-*` VMs with
  libvirt directly: making VMs is not something the product does.

## Installing

Never install, upgrade or start RAMpire on a machine, or change a VM that
isn't a `rampire-test-*` VM, without asking the user first, each time,
except for the existing live-suite permission below.

These need no permission:

- building and testing the build: `cargo build`, `cargo test`,
  `cargo xtask gate ...`, `cargo xtask package`, `tools/build.sh` without
  `install`, `tools/build.sh install-check` (throwaway containers), and
  running binaries from `target/`;
- the live suite, `cargo xtask live`, on the user's designated test host:
  it installs the current build there with `tools/build.sh install` and
  works only on its own `rampire-test-*` VMs. It may restart the controller;
  do not infer permission on any other host. If the test host is not
  established or the impact on non-test workloads is unclear, stop and ask.
