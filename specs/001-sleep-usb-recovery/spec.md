# Feature Specification: Sleep and USB Recovery

**Feature Branch**: `spec-kit-pilot`

**Created**: 2026-11-27

**Status**: Ready for planning; physical verification pending

**Input**: Pilot Spec Kit on the existing driver by defining and checking recovery
from sleep and USB disconnection without losing working input or saved preferences.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Reconnect the tablet without restarting (Priority: P1)

A user can unplug the tablet, continue using the Mac and reconnect the same tablet
without an application error or a manual driver restart.

**Why this priority**: Device absence is normal for a USB peripheral and previously
preceded a reported driver failure.

**Independent Test**: Disconnect/reconnect the tablet while the driver is running,
then confirm pen positioning, finger movement and the retained saved profile.

**Acceptance Scenarios**:

1. **Given** the driver works with a connected tablet, **When** the tablet is unplugged,
   **Then** its status becomes disconnected, settings remain accessible and no
   unhandled error dialog appears.
2. **Given** the tablet is disconnected, **When** it is reconnected and the desktop is
   usable, **Then** pen and finger input resume within 10 seconds without restarting
   the driver or saving a replacement profile.
3. **Given** no tablet is connected when the driver starts, **When** the user waits
   60 seconds and then connects it, **Then** absence remains a normal state and input
   resumes within 10 seconds after connection.

### User Story 2 - Resume after system sleep (Priority: P1)

A user can put the Mac to sleep and resume work with the same tablet and settings.

**Why this priority**: Ordinary power management must not require driver maintenance.

**Independent Test**: With the tablet connected, sleep the Mac for at least 30 seconds,
wake and unlock it, then test pen and touch in an expendable scratch window.

**Acceptance Scenarios**:

1. **Given** working pen/touch input, **When** the Mac sleeps and wakes, **Then** input
   resumes within 10 seconds of the unlocked desktop becoming usable.
2. **Given** a saved orientation and monitor selection, **When** the Mac wakes with the
   same display arrangement, **Then** the same pen mapping and touch settings apply.
3. **Given** a tablet disconnected during sleep, **When** the Mac wakes without it and
   it is connected later, **Then** both the absent state and later recovery work.

### User Story 3 - Wake displays and retain settings access (Priority: P2)

A user can let the displays sleep while the Mac remains awake, then continue using
both the tablet and its settings window.

**Why this priority**: Display sleep was suspected in an earlier report, but it is a
separate scenario from system sleep or USB power loss.

**Independent Test**: Sleep only the displays, wake them and verify mapping and settings
responsiveness; record any observed device disconnect separately.

**Acceptance Scenarios**:

1. **Given** an unlocked, awake Mac, **When** only the displays sleep and wake,
   **Then** pen/touch input and settings access resume within 10 seconds.
2. **Given** unchanged settings, **When** the user opens settings after waking,
   **Then** orientation remains editable and the saved profile is unchanged.

### User Story 4 - Interrupt a gesture safely (Priority: P2)

A user whose tablet disappears during a drag or scroll can continue operating the Mac
without a stuck synthetic mouse button or stale gesture after reconnection.

**Why this priority**: A recovered pointer is unusable if an interrupted interaction
continues indefinitely.

**Independent Test**: Interrupt a drag and, separately, a scroll in a scratch window,
reconnect and confirm that ordinary pointer movement/clicking works.

**Acceptance Scenarios**:

1. **Given** an active tablet drag, **When** the tablet disappears, **Then** the synthetic
   held button is released and no drag remains active after reconnection.
2. **Given** an active scroll, **When** the device disappears, **Then** no stale scroll
   resumes after reconnection; a fresh touch starts a new interaction.

### Edge Cases

- Repeated changes arrive in a short burst while settings are open.
- A dock loses power or disconnects several devices together; this is recorded as a
  distinct connection path, not assumed equivalent to unplugging only the tablet.
- Displays temporarily disappear; preserve saved monitor choices and check mapping
  again when the original arrangement returns.
- The background driver connection is lost independently of tablet absence. The UI
  must show an unavailable state without an unhandled error; automatic restart of a
  terminated background process is outside this pilot's recovery guarantee.
- Permissions are revoked externally. Record the missing permission and visible
  status; do not silently reset permissions or classify this as successful recovery.
- The user deliberately quits the driver. Wake/USB events must not override existing
  opt-in USB-launch preferences or be mistaken for an unwanted second running copy.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Treat tablet absence as an ordinary state and keep settings accessible.
- **FR-002**: Recover pen and touch after reconnect and after sleep within the defined
  10-second window without a manual driver restart.
- **FR-003**: Preserve saved orientation, monitor choices, pen margins, bindings and
  touch settings when no settings edit/save was requested.
- **FR-004**: Avoid unhandled errors and uncontrolled duplicate driver instances during
  the stated scenarios.
- **FR-005**: Cancel interrupted interactions and release held synthetic buttons when
  a device disappears; reconnect starts a fresh interaction.
- **FR-006**: Record display sleep, system sleep, USB-only changes, dock changes and
  background-driver loss as separate scenarios and observations.
- **FR-007**: Keep verification isolated from the user's settings and installed driver;
  physical actions occur in a coordinated session with the user.
- **FR-008**: Keep each scenario's observed result, environment and evidence separate
  from expected behavior. An unexecuted scenario remains pending.

### Key Entities

- **Recovery scenario**: Initial state, physical action, expected recovery and target time.
- **Run baseline**: Driver/OS versions, connection route, display arrangement, relevant
  saved preferences and the existing permission state; excludes identifying secrets.
- **Verification result**: Scenario ID, timestamp, repetition count, measured recovery,
  actual input behavior, before/after preferences, verdict and redacted evidence.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Three consecutive tablet disconnect/reconnect cycles each restore both
  pen and touch within 10 seconds, with zero unhandled error dialogs.
- **SC-002**: Three system-sleep cycles of at least 30 seconds each restore input
  within 10 seconds after the unlocked desktop is usable.
- **SC-003**: Three display-only sleep cycles restore input and settings access within
  10 seconds; these are recorded separately from system sleep.
- **SC-004**: Every completed scenario preserves the saved settings when no edit was
  requested, and leaves no uncontrolled duplicate driver instance or stuck drag.
- **SC-005**: Every planned hardware scenario has a recorded outcome of passed,
  failed, pending or obstructed, with evidence or the explicit reason it was not run.

## Assumptions

- The first installation environment is an Apple Silicon Mac and Wacom CTH-661 with
  already granted permissions; clean-account installation is a separate task.
- Ten seconds is an initial acceptance target for this pilot, not a measured promise
  about the existing driver. Revise it explicitly if evidence justifies a change.
- Public bamboo30 is the baseline. This pilot first adds process and verification
  artifacts; it does not assume an unfixed sleep defect or prescribe a source fix.
- The current user's dock route and an optional direct route must be recorded during
  hardware checks. A route that cannot be tested remains pending.
- Driver/OS versions are captured per session. The historical macOS 27.2 result does
  not certify the current macOS 27.2.1 session or a later OS.
- Pressure behavior in Curve, public application identity, new gestures and broad
  architecture refactoring are outside this pilot.
