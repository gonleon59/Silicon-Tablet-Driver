# Research and Decisions

## Existing discovery and GUI recovery

**Decision**: Reuse bamboo30 and existing hotplug/RPC tests as the software baseline.
**Rationale**: Bamboo27 already addressed mutable device-list enumeration and guarded
GUI refreshes against transport loss. Its report explicitly leaves physical sleep,
USB and dock checks unverified. There is no new reproduced sleep failure in this pilot.
**Alternatives**: Adding a wake observer or forcing daemon restarts immediately would
prescribe a cause without evidence and could duplicate existing discovery work.
**Evidence**: [bamboo27 report](../../docs/BAMBOO_HOTPLUG_FIX.md),
`OpenTabletDriver/Devices/RootHub.cs`, `OpenTabletDriver.Daemon/DriverDaemon.cs`,
`OpenTabletDriver.UX/Controls/TabletSwitcherPanel.cs`,
`OpenTabletDriver.UX/RPC/TabletQuery.cs`.

## Tool setup and scope

**Decision**: Pin official Spec Kit 1.4.5, use the Codex skills integration and Bash,
with runtime events disabled; install no optional extensions in this adoption.
**Rationale**: This supplies the core constitution/spec/plan/tasks processes without
changing driver execution or enabling automatic event commands.
**Alternatives**: Installing every extension or adding a custom workflow is unnecessary
for one verification pilot. A neutral integration remains available for contributors
using other agents; this branch intentionally demonstrates Codex integration.
**Evidence**: [release v1.4.5](https://github.com/github/spec-kit/releases/tag/v1.4.5),
[Codex integration](https://github.github.io/spec-kit/integrations/codex.html).

## Physical verification

**Decision**: Separate display-only sleep, system sleep, USB-only changes and dock
changes. Use three repetitions for primary stories and an initial 10-second target.
**Rationale**: Their failure paths differ; an old display-sleep suspicion is not a
confirmed system-sleep defect. Counts/time limits are explicit acceptance targets,
not retrospective measurements.
**Alternatives**: Treating every failure as USB loss would obscure the original cause.
**Evidence**: User selected sleep/reconnect as the first pilot; existing hotplug notes
separate deterministic coverage from these physical scenarios.

## Data and result publication

**Decision**: Store a redacted result matrix in this feature, keep raw settings/logs
outside the repository, and compare relevant saved preferences locally.
**Rationale**: Profile preservation needs before/after evidence, but public full
profiles/logs can reveal local paths and device metadata.
**Alternatives**: Publishing raw diagnostics is unnecessary. A single global "passed"
label cannot represent unexecuted routes and environments.

No implementation-design question remains unresolved. Actual physical outcomes are
pending measurements; recording them as pending is not a design clarification.
