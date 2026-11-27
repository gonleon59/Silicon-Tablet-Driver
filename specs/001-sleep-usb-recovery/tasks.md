# Tasks: Sleep and USB Recovery

**Input**: [spec.md](spec.md), [plan.md](plan.md), research.md, data-model.md and contracts/.
**Organization**: The adoption/software baseline is complete; user-story hardware work
remains pending a coordinated session. These checks do not prescribe a runtime fix.

## Phase 1: Setup

- [x] T001 Pin Spec Kit 1.4.5 in eng/spec-kit-requirements.txt, initialize .specify/ and .agents/skills/ with events disabled, and retain its license in docs/licenses/SPEC_KIT_MIT.txt.
- [x] T002 Adopt the existing project principles in .specify/memory/constitution.md and document usage in docs/SPEC_KIT.md.

## Phase 2: Foundational verification

- [x] T003 Complete specs/001-sleep-usb-recovery/spec.md, plan.md, research.md, data-model.md, contracts/recovery.md and checklists/requirements.md; resolve actual upstream templates without modifying generated commands.
- [x] T004 Validate the integration/prerequisites and run the focused existing software suite; record exact results in specs/001-sleep-usb-recovery/verification.md.
- [ ] T005 Capture the coordinated session baseline in specs/001-sleep-usb-recovery/verification.md, following [data-model.md](data-model.md) fields Baseline.driverVersion, Baseline.osVersion, Baseline.connectionRoute, Baseline.permissions and Baseline.savedPreferences; initialize per-case records using RecoveryResult.scenarioId, RecoveryResult.verdict, RecoveryResult.completedCycles, RecoveryResult.recoverySeconds, RecoveryResult.actualBehavior, RecoveryResult.settingsPreserved and RecoveryResult.evidence from that same canonical model.

## Phase 3: User Story 1 - USB recovery (P1, first hardware increment)

**Goal**: Normal absence and input recovery without manual restart.
**Independent test**: H01/H02, then the separate dock route H08 if available.

- [ ] T006 [US1] Execute H01/H02 from specs/001-sleep-usb-recovery/contracts/recovery.md and record observed cycles, timing, pen/touch response and settings comparison in specs/001-sleep-usb-recovery/verification.md.
- [ ] T007 [US1] Execute the distinct H08 dock scenario, or record why it remains pending, in specs/001-sleep-usb-recovery/verification.md.

## Phase 4: User Story 2 - System sleep recovery (P1)

**Goal**: Recovery with the tablet attached and with it disconnected during sleep.
**Independent test**: H03/H04 with the stated timing and repetition criteria.

- [ ] T008 [US2] Coordinate H03/H04 from specs/001-sleep-usb-recovery/quickstart.md and record actual sleep, wake, input and profile observations in specs/001-sleep-usb-recovery/verification.md.

## Phase 5: User Story 3 - Display sleep (P2)

**Goal**: Separate display power management from system/device loss.
**Independent test**: H05, recording whether the Mac remained awake.

- [ ] T009 [US3] Execute H05 from specs/001-sleep-usb-recovery/contracts/recovery.md and record input, settings access and any independently observed device event in specs/001-sleep-usb-recovery/verification.md.

## Phase 6: User Story 4 - Interrupted interaction (P2)

**Goal**: No stale drag/scroll after a physical interruption.
**Independent test**: H06/H07 in an expendable scratch window.

- [ ] T010 [US4] Execute H06/H07 and record button release, fresh clicking/gestures and any stuck input in specs/001-sleep-usb-recovery/verification.md.

## Phase 7: Review and evidence reconciliation

- [ ] T011 Reconcile all per-case fields in specs/001-sleep-usb-recovery/verification.md against [data-model.md](data-model.md) and SC-001 through SC-005; preserve pending/obstructed cases and link only sanitized evidence.
- [ ] T012 Record the final decision and any reproduced defect's scoped follow-up in specs/001-sleep-usb-recovery/verification.md; require a confirmed cause and original reproduction before proposing executable changes.

## Dependencies and execution strategy

T001 -> T002 -> T003 -> T004 -> T005 precede physical work. After the shared baseline,
US1, US2, US3 and US4 are logically independent. Execute them sequentially on this Mac
so a sleep/USB action cannot invalidate another observation. T011/T012 follow the
recorded cases and must not convert pending checks into passed ones.

The first useful hardware increment is US1 (H01/H02). Other stories can then be
verified without requiring a source change. Read-only review of this specification
can occur separately from hardware work; no parallel destructive hardware example is
appropriate on a single shared machine. The absence of [P] markers is intentional.
