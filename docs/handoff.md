# Engineering handoff

Persistent technical findings and decisions for developers and coding
agents. Read the [roadmap](roadmap.md) for open work, [development](development.md)
for stable design and [testing](testing.md) for verification requirements.
Do not duplicate these documents or maintain a session-by-session diary.

## Current findings

- **Simulated-host coverage is incomplete.** The current testing guide and
  roadmap describe the remaining context/path and workflow work. Until the
  simulated host covers an operation, the live suite is the workflow check.
  Do not claim that all TUI workflows run in the gate.
  Source: [testing](testing.md#the-simulated-host) and [roadmap](roadmap.md#testing).
- **Platform claims need distinct evidence.** A Linux gate, container package
  install check and native Windows check establish different things. Windows
  guest deployment is parked; refer to the current
  [platform-specific checks](development.md#platform-specific-checks).
- **Live testing can affect the controller.** The suite installs the build
  and operates on its own test VMs. Follow the designated-host permission
  in [AGENTS.md](../AGENTS.md#installing).

These entries are documentation-derived, not new runtime measurements.

## Adding or updating a finding

Record the date, exact source/build identity, environment, observation or
decision, evidence (command, output/report path, issue or PR), remaining
uncertainty and next verification. For a design decision, include the
alternatives considered and why the chosen boundary or contract matters.
Distinguish measured evidence from a hypothesis. Supersede stale findings
with new evidence rather than silently deleting an unresolved problem.
Never include credentials, private VM names, site configuration or guest
data. Keep open implementation tasks in the roadmap.
