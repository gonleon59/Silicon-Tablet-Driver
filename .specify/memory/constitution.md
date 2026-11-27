# Silicon Tablet Driver Constitution

## Core Principles

### I. Preserve working input and user configuration

Changes MUST preserve explicitly saved orientation, monitor selection, pen margins,
bindings and touch settings unless the requested change explicitly requires a migration.
Pen mapping and physical touch coordinates MUST remain independent. A missing tablet
is a supported runtime state; disappearance alone MUST NOT be treated as an application
error. Schema or identity migrations MUST document their compatibility and recovery path.

### II. Match claims to evidence

Reports MUST separate confirmed failures, hypotheses, deterministic tests and physical
hardware checks. A passing test suite MUST NOT be described as proof of sleep/wake,
USB/dock recovery, native pressure compatibility or clean-account permissions.
Unexecuted or obstructed scenarios MUST remain explicitly unverified. Tests MUST cover
observable behavior and the original failure when a defect has been reproduced.

### III. Make changes bounded and reproducible

Each change MUST state its expected behavior, scope, acceptance criteria and relevant
verification. Reuse existing .NET, Swift and CI conventions. Run checks appropriate to
the changed area; executable driver changes MUST meet the repository's established
test/package requirements. Do not expand a small change into an unrelated refactor.
Development and tests MUST use an isolated checkout and temporary data rather than
overwrite the installed driver or the user's profile as an implicit test side effect.

### IV. Respect native lifecycle and resource ownership

Native resources, event subscriptions and owned processes MUST have explicit cleanup.
Gesture cancellation and disposal MUST release held synthetic buttons and pending
interaction state. Use supported macOS APIs, make permission requirements visible,
and distinguish display sleep, system sleep, device loss and daemon transport loss.
Do not introduce private touchpad APIs or application-wide rotation shortcuts.

### V. Publish accurately and preserve provenance

Retain upstream history, authorship, LGPL notices and the applicable licenses of
development tools. Disclose AI assistance under AGENTS.md. Public artifacts MUST
exclude credentials, signing keys, device serials, personal profiles, raw private
diagnostics and machine-specific paths. State tested OS/builds and distinguish local
or ad-hoc signatures from Developer ID signing and notarization.

## Scope and Compatibility

The current experimental target is macOS on Apple Silicon with Wacom Bamboo CTH-661.
The existing OpenTabletDriver application, settings and IPC identity remains in use.
Other platforms and tablets are not certified by local CTH-661 checks. Existing
English/Russian UI behavior and upstream interfaces MUST be preserved within the
scope of each change. Permission resets, driver installation and disruptive hardware
actions require a concrete user-authorized test session.

## Development Workflow and Verification

Use a reviewable branch, record a bounded specification or assessed defect, then plan,
implement and verify the agreed scope. For hardware work, retain a scenario matrix
with expected/actual results, exact versions and evidence. Mark unavailable checks
pending; do not invent observations. Spec Kit is a development aid and MUST NOT become
a runtime dependency of the driver or automatically publish/install builds.

The initial pilot establishes sleep/USB recovery requirements and an executable
software baseline. Physical sleep and unplug/replug checks remain a separate,
coordinated stage. Existing guides and CI remain the source of build commands.

## Governance

This document records project rules already established in the repository and by the
maintainer. Amendments MUST explain the changed rule and its effect on existing work.
Use major versions for incompatible rule changes, minor versions for new principles
and patch versions for clarifications. Review each specification and implementation
against these rules and record any justified exception. User instructions and the
repository's contribution and license obligations remain applicable.

**Version**: 1.0.0 | **Ratified**: 2026-11-27 | **Last Amended**: 2026-11-27
