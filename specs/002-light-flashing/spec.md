# Feature Specification: Light flashing and power state

**Feature Branch**: `002-light-flashing`

**Created**: 2026-12-12

**Status**: Implemented

**Input**: User description: "The system should know when the light goes 0% then 100% and so on. Power state should show whether the machine is on or off, and must turn off when it needs to."

## User Scenarios & Testing

### User Story 1 - Detect a flashing light (Priority: P1)

Wilson points the sensor at a light that alternates between dark and bright. The system reports that it is flashing, separately from the on/off verdict.

**Independent Test**: Cover and uncover the sensor several times in a few seconds and watch the Flashing tile turn on.

**Acceptance Scenarios**:

1. **Given** the reading alternates between ≤10 % and ≥90 % three times within three seconds, **When** that happens, **Then** Flashing is on.
2. **Given** the reading is steady, **When** three seconds pass, **Then** Flashing is off.
3. **Given** Flashing is on, **When** Wilson looks at the dashboard, **Then** Power state is unaffected by Flashing.

### User Story 2 - Power state reflects the light verdict (Priority: P1)

The Power state tile shows On when brightness has been above the threshold for the hold time, and Off as soon as brightness falls below the lower hysteresis band.

**Independent Test**: Raise and lower the threshold above and below the current brightness and watch the tile follow.

**Acceptance Scenarios**:

1. **Given** brightness ≥ threshold + 5 for the hold time, **When** the hold completes, **Then** Power state is On.
2. **Given** brightness ≤ threshold − 5, **When** the reading arrives, **Then** Power state is Off immediately.
3. **Given** brightness between the two bands, **When** it stays there, **Then** Power state does not change.

### User Story 3 - The reading must be trustworthy (Priority: P2)

The dashboard must not claim a verdict the sensor cannot support. When the light input contradicts itself, the panel reports a stable value rather than flapping.

**Independent Test**: Point the sensor at a blinking indicator and confirm the reported brightness is stable, or that the limitation is visible.

**Acceptance Scenarios**:

1. **Given** the sensor sees alternation, **When** readings are published, **Then** the flash counter increments so the cause is visible.
2. **Given** the sensor sees a steady light, **When** the panel is observed, **Then** the flash counter stays still.

### Edge Cases

- Light alternating faster than the sample rate: counter climbs, brightness may alias.
- Sensor unplugged: entities go unavailable rather than freezing at the last value.
- Hold time set to 0: treated as 1 second, so at least one sample is required.
- Board reboot: flash counter resets, Power state persists in Home Assistant.

## Requirements

- **FR-001**: The system MUST report a Flashing state when the light crosses between low and high zones three times within three seconds.
- **FR-002**: The system MUST expose a count of those transitions since boot.
- **FR-003**: Power state MUST turn On only when brightness is above threshold + 5 continuously for the hold time.
- **FR-004**: Power state MUST turn Off immediately when brightness is at or below threshold − 5.
- **FR-005**: Flashing MUST NOT change Power state.
- **FR-006**: The dashboard MUST show Flashing, Power state, brightness, threshold and hold time together.
- **FR-007**: The percentage calibration MUST be derived from measured voltage, not assumed.

## Success Criteria

- **SC-001**: A deliberate change in light is visible on the dashboard within two seconds.
- **SC-002**: Power state never chatters more than once per minute with a steady light.
- **SC-003**: When the light input is unreliable, the flash counter makes that visible within one minute.

## Assumptions

- Brightness is a proxy for machine power. If the machine has no steady light, the verdict will not match reality and the rule must change to command-based.
