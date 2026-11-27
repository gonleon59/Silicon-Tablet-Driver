# Verification Record: Sleep and USB Recovery

**Updated**: 2026-11-27
**Branch baseline**: public bamboo30, `cbfd5a207feef3dfc170de165e1a4f7345300c10`.
**Current result**: Tool/process adoption checked; physical recovery remains pending.

## Observed environment

- Mac mini M4 / Apple Silicon.
- macOS 27.2.1, build 26B131, read from the current machine.
- Installed application reports `0.6.7-bamboo30`; no new build was installed.
- Connection route, current permissions and saved-preference comparison are not yet
  captured for a coordinated hardware session. The tablet's current presence and
  functional pen/touch input have not been checked in this software-only stage.

## Software evidence from this pilot

| Check | Result |
| --- | --- |
| Official Specify CLI | 1.4.5, Python 3.13.15, ARM64 |
| Initialization | Bundled assets, Codex skills, Bash; runtime events disabled |
| Integration integrity | OK; zero modified/missing managed files or invalid manifest paths |
| Constitution/spec/plan/tasks templates | Resolved through the installed CLI |
| Existing focused xUnit suite | 51 passed, 0 skipped, 0 failed |
| Included test classes | DeviceHotplugTests, TabletQueryTests, BambooGestureLifecycleTests, NativeSettingsSnapshotTests |
| Requirements quality | 16 checks passed; these concern the spec, not hardware results |

The focused suite ran in an isolated checkout and did not start the installed driver,
discover physical hardware or modify the user's profile. Full driver packaging was
not repeated because no driver/runtime/build source changed in this adoption.
Local logs remain outside the repository.

Restore/build also emitted the existing NU1902 warning for MessagePack 2.5.302
([GHSA-qhrr-8q5h-9q3h](https://github.com/advisories/GHSA-qhrr-8q5h-9q3h)). It is a
separate dependency-review item, not a failing recovery test or a fix in this branch.

## Physical matrix

| Scenario | Verdict | Completed cycles | Recovery time | Settings preserved | Actual result / missing evidence |
| --- | --- | --- | --- | --- | --- |
| H01 Start absent, then connect | pending | 0 | not measured | not-checked | Requires coordinated startup/connection |
| H02 Tablet-only USB reconnect | pending | 0 | not measured | not-checked | Requires physical reconnect and pen/touch checks |
| H03 System sleep/wake | pending | 0 | not measured | not-checked | Requires real sleep/wake and input observations |
| H04 Disconnect during sleep | pending | 0 | not measured | not-checked | Requires real sleep and later reconnection |
| H05 Display-only sleep/wake | pending | 0 | not measured | not-checked | Requires display-only action and awake-state confirmation |
| H06 Interrupt drag | pending | 0 | not measured | not-checked | Requires scratch-window drag interruption |
| H07 Interrupt scroll | pending | 0 | not measured | not-checked | Requires scratch-window scroll interruption |
| H08 Dock detach/reattach | pending | 0 | not measured | not-checked | Current connection route not recorded |

## Decision

No new sleep/USB defect has been established. The 51 software passes do not prove any
row in the physical matrix. Next: capture the hardware baseline with the maintainer
and begin H02. If a reproducible failure occurs, record its original symptom, exact
action and evidence before choosing a scoped remediation.

AI assistance was used for setup, review and these documentation artifacts.
