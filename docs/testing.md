# Testing

How RAMpire is tested, so a bug is found by a test before a person finds
it in the TUI. Every bug found gets a test that fails without its fix, at
the lowest of these layers that can show it.

| Layer | What it shows | Where | Runs |
|---|---|---|---|
| Unit tests | One function or screen: parsing, policy, a TUI view drawn into a buffer, a key pressed | Beside the code, `#[cfg(test)]` | In the gate, every change |
| Simulated host | Whole workflows through the flows and the TUI, against a fake libvirt, guest agent and journal that fail as real ones do | Being built (see below) | In the gate, every change |
| Live suite | What only real VMs show: the guest service installing and reporting in, the control channel, restarts, what is on the screen | `cargo xtask live` | On a host set up for it, before a release and after any change to a flow, the TUI's tasks, the guest or libvirt code |

## Verification tiers

Choose the highest applicable tier from the actual diff, not the task title.
Every change still requires the repository gate; the tiers add evidence,
they do not replace it.

| Tier | Change | Additional verification |
|---|---|---|
| 0 | Prose and comments only | Review the entire diff, links and commands; no live suite needed. |
| 1 | Internal logic, refactoring, build or test tooling | Focused unit/regression tests; check affected platforms and existing contracts. |
| 2 | CLI, TUI, guided flows, configuration and operator workflows | Full affected user journeys, including refusal, cancellation, failure, recovery and observed final state; live scenarios for changed flows or TUI tasks. |
| 3 | Controller, memory policy, protocol, guest service, libvirt or deployment changes | Relevant live scenarios plus baseline/candidate comparison of safety invariants and any affected timing, memory or resource usage; package/install checks when deployment changes. |

The simulated host is not complete. Use its implemented cases, and the
live suite for missing workflow coverage; record untested paths rather than
treating missing coverage as a pass. A TUI render or simulated task-completion
test does not establish that the real operation completes.

For an operator workflow, follow the actual entry point through validation,
questions, shared operation, backend effect and final UI/CLI result.
Check the real or simulated authoritative state, including persistence across
reload/restart where relevant. Check that a declined or failed operation
does not falsely report success or leave inconsistent state. Verify that
equivalent CLI and TUI actions use the same semantics.

For a performance or safety-sensitive change compare the same scenario,
workload, environment and settings before and after the change. Record the
source identities, raw measurements and units; never estimate a measurement
that was not made. Relevant invariants include host reserve, per-VM bounds,
request ordering, and reconciliation after failure. Run live tests only
under the host permissions in [AGENTS.md](../AGENTS.md).

## Evidence and review

Use a clean checkout or separate worktree based on the current target branch
for merge verification. Record the exact tested source identity (including
a dirty-tree identity if applicable). Review the entire diff, not just
passing checks, and compare failing tests against the base when useful.
Retain existing assertions; do not mask failures by skipping or weakening
tests. Report deliberate skips and missing environments separately.

A PR or handover should include this compact report:

```text
source: <commit or dirty build identity>
base: <commit, if compared>
tier: <0–3 and reason>
environment: <OS, relevant Rust/libvirt/QEMU/guest versions>
checks: <exact commands and observed exit status>
tests: <actual passed/failed/ignored/skipped counts, or not run>
workflows: <scenarios, outcomes and report paths>
regressions: <measured differences or not applicable/not measured>
not tested: <missing coverage and reason>
review: <findings or none after reviewing the diff>
verdict: ready for review | not yet: <blocker>
AI assistance: <tool, exact model if known, role>
```

A successful gate alone is not evidence that a live workflow works.
Do not declare readiness while required evidence or critical fixes are
outstanding. Where test output does not provide counts, state that rather
than deriving invented totals.

## Unit tests

`cargo xtask gate local` runs them all. The TUI's tests draw each screen
into a buffer at several sizes and themes and press keys through
`App::on_key` ([development](development.md#the-tui-and-its-tests)).
A test that needs a task's flow sends its events (`Msg::Task`) as the
flow would.

## The live suite

```bash
cargo xtask live                       # install this build, every scenario
cargo xtask live --no-install add-running settings
cargo xtask live --keep                # leave the test VMs for a look
```

It installs this checkout's build on this host (`tools/build.sh
install`), makes small VMs named `rampire-test-*` from cloud images
(Debian 13 with a guest agent that runs commands, Rocky Linux 10 with one
that doesn't, as RHEL ships it), and works through what a person does:

| Scenario | What a person does | What must hold |
|---|---|---|
| `add-declined` | Starts an add in the TUI and answers No | The task says Not done; the definition is as it was; the VM isn't managed |
| `add-cancelled` | Starts an add and cancels it (`x`) as soon as it is working | However far it got, the VM is whole: managed and healthy, or not managed with its old definition back |
| `add-running` | Adds a running VM in the TUI: its menu, the form with Minimum RAM 1GB and Maximum RAM 3GB typed in, the questions | The task's window opens as the form closes and stays open; each question is one expected, asked once; the add ends Done; the guest publishes; `doctor` finds nothing; the VM starts with 1 GiB and its device holds 2 GiB |
| `add-off` | Adds a VM that is shut off: the disk way | As above |
| `restart-open` | The VM restarts while the TUI is open | Nothing is written over the screen; the errors list has nothing from stderr; it reports in again |
| `settings` | `rampire set VM min_ram=1536MB`, and Yes to the restart it takes | It exits 0; the VM now starts with 1536 MiB and stays healthy |
| `upgrade` | `rampire vm upgrade VM` | As above |
| `memory-load` | A program in the Debian VM takes all its free memory and 768 MiB more, 64 MiB a second, holds it 90 s and ends | The VM grows by at least 576 MiB with a grant of 64 MiB or more, not in steps of a few MiB, and gives back at least half of its growth within 3 minutes of the end |
| `vm-gone` | Deletes a managed test VM from libvirt behind RAMpire's back and restarts the controller | The controller runs and manages the others, logging `vm_setup_failed`; `vm remove` takes the gone VM out |
| `remove` | Removes each test VM in the TUI | Not managed after; its definition has none of RAMpire's parts |

After every scenario the controller must be running, and in
`restart-open`'s two minutes of the TUI polkitd may open no more than 40
descriptors: RAMpire asking polkit for every read once ran it out of
them, and it then refused the controller (`ls` reads polkitd's
descriptors).

The controller reads a VM's RAM over its one libvirt connection, and
what it reads must be what `virsh` reads, or every recorded setup would
look changed. libvirt's test driver can't run QEMU, so one test compares
the two on a real running VM, reading only:

```bash
cargo test -p rampire-host --lib --no-run   # names the test binary
sudo env RAMPIRE_SESSION_VM=VM RAMPIRE_SESSION_ALIAS=ALIAS \
  target/debug/deps/rampire_host-HASH --ignored reads_a_real_vm_as_virsh_does
```

Each command and the TUI run in tmux, at 150x45, and are read off the
screen as a person sees them. On every read the screen is checked for
what must never be on it: a row written over the TUI, `libvirt:`
messages, a panic. Questions are answered from a table: one that isn't
in it, or one asked twice, is a failure. No VM command asks about the
pool, so a question about it fails too.

The report, with the screen at each failure and a log of every question
and answer, is `target/live/report.md`. The test VMs are deleted at the
start and the end, unless `--keep`.

### Setting a host up for it

The suite runs as an ordinary user with these commands allowed through
sudo without a password, in `/etc/sudoers.d/rampire-live`:

```text
USER ALL=(root) NOPASSWD: /usr/bin/rampire, /usr/bin/virsh, /usr/bin/virt-install, /usr/bin/qemu-img, /usr/bin/journalctl, /usr/bin/dnf, /usr/bin/ls, /usr/bin/systemctl
```

(`dnf` installs the build; it is root in all but name.) The VMs' disks go
in a libvirt storage pool the user owns, named in `site/build.env` as
`RAMPIRE_LIVE_DIR=/path`:

```bash
sudo virsh pool-define POOL.xml   # type dir, target /path, owner and group the user's
sudo virsh pool-build rampire-test && sudo virsh pool-start rampire-test
```

It also needs `tmux`, `curl`, `qemu-img` and libvirt's `default` network,
and about 4 GiB of RAM and 3 GiB of disk for its two VMs. It builds with
two jobs (`CARGO_BUILD_JOBS` changes that), and before the build and each
test VM it checks the host's free memory: without room for it and 2 GiB
besides, it stops and starts nothing. Run nothing heavy beside it.

## The simulated host

Being built: the flows and the TUI run in the test process against a
fake host, a step at a time, so a whole `vm add` (questions, waits, a VM
that restarts, a guest agent that stops answering, a command that fails)
is checked on every change without a VM. Until then, a workflow is
checked by the live suite.
