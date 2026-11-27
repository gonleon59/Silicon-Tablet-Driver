# Pilot Validation Guide

## Software-only setup

Use an isolated checkout of `spec-kit-pilot`. Install Python 3.11+, uv and the
[development CLI pin](../../eng/spec-kit-requirements.txt):

```sh
uv tool install 'specify-cli==1.4.5'
specify --version
specify integration status
export SPECIFY_FEATURE_DIRECTORY=specs/001-sleep-usb-recovery
.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks
```

The export selects this feature in a new checkout: `.specify/feature.json` is purposely
machine-local and ignored. It does not select a Git branch. Start the agent from this
repository when invoking the installed `$speckit-*` skills. Use the existing documents
instead of rerunning `$speckit-specify` and creating a second numbered feature.

Run the existing behavior baseline with .NET 10:

```sh
dotnet test OpenTabletDriver.Tests -c Release --nologo -m:1 \
  --filter 'FullyQualifiedName~DeviceHotplugTests|FullyQualifiedName~TabletQueryTests|FullyQualifiedName~BambooGestureLifecycleTests|FullyQualifiedName~NativeSettingsSnapshotTests'
```

This checks deterministic hotplug/RPC/gesture/profile behavior; it does not discover
the installed tablet or prove wake recovery. No driver package installation is required
for this documentation/tooling adoption. If executable source changes later, run the
full test suite and ARM64 package verification under CONTRIBUTING.md as well.

## Coordinated hardware session

1. Save work in other apps. Confirm that the maintainer is ready to disconnect USB
   and sleep/wake the Mac. Use a disposable scratch window for interaction checks.
2. Record the actual installed driver and OS versions, connection route, display
   arrangement, existing permissions and relevant saved preferences. Keep private
   captures outside the repository; do not change settings merely to obtain a baseline.
3. Start with H02 (tablet-only reconnect), then H05 (display sleep), H03/H04 (system
   sleep), H06/H07 (interrupted gestures). H01 and H08 require their stated setup.
4. For each cycle, time recovery from the event in spec.md, check pen/touch, settings
   access, retained preferences, ordinary clicking and owned running instances.
5. Fill verification.md using the data-model fields. Record actual failures and stop
   the affected scenario if input becomes stuck or an error appears; preserve the
   exact reproduction before attempting a fix. Leave unrelated scenarios pending.

Use the Mac's normal sleep controls in the coordinated session. There is no script
here that sleeps the computer, disconnects USB, resets permissions or restarts the
installed driver. Hardware completion requires the observations in the recovery
contract, not a passing requirements checklist.

## Next decision

Review [verification.md](verification.md). If a failure is reproduced, assess its cause
and scope before changing the driver. The bundled bug extension may be installed
locally at that point with `specify extension add bug`. If the matrix passes, record
that environment and evidence; do not invent a source fix just to complete a workflow.
