# Implementation Plan: Sleep and USB Recovery

**Branch**: `spec-kit-pilot` | **Date**: 2026-11-27 | **Spec**: [spec.md](spec.md)

**Input**: `specs/001-sleep-usb-recovery/spec.md`

## Summary

Adopt the official pinned Spec Kit scaffolding and use the existing bamboo30 behavior
as the starting point for a documented recovery verification pilot. Run existing
software checks, then execute a separate physical matrix with the maintainer. Change
runtime source only if those checks establish a reproducible defect; record that as
an assessed, bounded follow-up rather than assuming sleep is the cause of an old crash.

## Technical Context

**Language/Version**: Existing C#/.NET 10 and Swift 5-mode driver; Python 3.11+ and Bash
for Spec Kit 1.4.5 development tooling only.

**Primary Dependencies**: Existing HidSharp device discovery, StreamJsonRpc transport,
SwiftUI/AppKit settings and native macOS input output. No new driver dependency.

**Storage**: Existing user JSON profile; reviewed Markdown artifacts in this feature.
Private logs and full local snapshots remain outside the repository.

**Testing**: Existing xUnit hotplug, RPC, gesture lifecycle and native profile tests;
Spec Kit template/prerequisite checks; a separate physical CTH-661 scenario matrix.

**Target Platform**: Apple Silicon macOS, CTH-661. Current inspected environment is
macOS 27.2.1 (26B131) with installed 0.6.7-bamboo30. This is not a hardware pass.

**Project Type**: Existing desktop driver fork with native settings and a daemon.

**Performance Goals**: Initial physical recovery target is 10 seconds as defined in
spec.md; it remains an acceptance criterion until measured.

**Constraints**: No installed-driver/profile replacement, permission reset, system
sleep command or USB action during automated preparation. No automatic lifecycle
hooks, external extensions or autonomous workflow dispatch are enabled.

**Scale/Scope**: One pilot feature, four user stories, eight physical scenarios.
No production source changes are needed merely to adopt the process.

## Constitution Check

Pre-research and post-design checks pass:

- I: Preserve configuration and pen/touch independence; compare meaningful profile
  settings after hardware actions, without persisting an artificial test profile.
- II: Keep software evidence separate from pending physical observations.
- III: Use an isolated branch and existing tests; do not add speculative runtime fixes.
- IV: Cover interruption/disposal and distinguish device versus transport loss.
- V: Retain upstream/tool licenses, disclose AI use and keep private captures local.

No exception is requested. Hardware execution is a future coordinated session, not
an implicit consequence of checking a requirements-quality checklist.

## Project Structure

### Documentation (this feature)

```text
specs/001-sleep-usb-recovery/
  spec.md
  plan.md
  research.md
  data-model.md
  contracts/recovery.md
  quickstart.md
  tasks.md
  verification.md
  checklists/requirements.md
```

### Source Code (repository root)

```text
.agents/skills/speckit-*/SKILL.md       # Official Codex skills, unmodified
.specify/                             # Official templates/scripts/workflow + constitution
docs/SPEC_KIT.md                       # Adoption/version/use notes
eng/spec-kit-requirements.txt          # CLI version pin, development-only
OpenTabletDriver.Tests/                # Existing software evidence; not changed
OpenTabletDriver/Devices/              # Existing hotplug path; inspect if a failure appears
OpenTabletDriver.Daemon/               # Existing device/configuration lifecycle
OpenTabletDriver.UX/                   # Existing GUI transport/mapping behavior
```

**Structure Decision**: Keep driver architecture and build paths intact. Use the
upstream templates and commands instead of adding a custom orchestration layer.

## Implementation and Verification Order

1. Pin/install Spec Kit, initialize Codex skills with runtime events disabled, adopt
   project principles and produce the feature/design artifacts.
2. Validate generated-file integrity, active-feature resolution and existing focused
   tests in the isolated checkout. Record exact results in verification.md.
3. With the maintainer present, capture a baseline and execute the matrix from
   quickstart.md. Begin with USB-only cycles; then display sleep, system sleep and
   gesture interruption. Record failed or unavailable cases instead of hiding them.
4. For a reproducible failure, preserve the reproduction/evidence and prepare a
   scoped fix using the bug workflow or a revised implementation plan. Run the
   original reproduction and relevant regressions after changing executable code.
5. Keep this adoption on the pilot branch for review. Merging the branch, installing
   a new driver or making a binary release is a separate concrete action.
