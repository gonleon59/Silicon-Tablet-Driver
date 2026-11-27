# Verification Data Model

These are Markdown record fields, not new persisted driver or RPC schemas.

## Baseline

- `Baseline.driverVersion`: Required exact application version.
- `Baseline.osVersion`: Required exact OS version/build for the current run.
- `Baseline.connectionRoute`: Required route description; `not-recorded` is permitted
  only before physical execution and prevents a hardware-passed claim.
- `Baseline.permissions`: Required observed input-monitoring/accessibility state;
  `not-checked` is permitted before hardware execution.
- `Baseline.savedPreferences`: Relevant saved mapping/binding/touch values compared
  locally; public output records whether they match, not a full private profile.

## RecoveryResult

- `RecoveryResult.scenarioId`: Required unique ID from the recovery contract.
- `RecoveryResult.verdict`: One of `passed`, `failed`, `pending`, `obstructed`.
- `RecoveryResult.completedCycles`: Nonnegative count of cycles actually observed.
- `RecoveryResult.recoverySeconds`: A nonnegative observed time per completed cycle;
  absent if no cycle was executed. Never substitute the 10-second target as a result.
- `RecoveryResult.actualBehavior`: Required observation, or reason the case is pending.
- `RecoveryResult.settingsPreserved`: `yes`, `no`, or `not-checked`.
- `RecoveryResult.evidence`: Redacted evidence reference for a passed/failed case;
  pending cases state the missing observation instead.

A scenario passes only when its required cycles and checks pass. Software test passes
do not transition a physical scenario from pending to passed. A later run appends its
new observation and environment rather than overwriting historical evidence.
