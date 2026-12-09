# Feature Specification: Coffee machine status panel

**Feature Branch**: `001-coffee-machine-panel`

**Created**: 2026-12-09

**Status**: Draft

**Input**: User description: "The panel should show a verdict that coffee machine is on or off. The panel is action-feedback automation for turn on or off a coffee machine. The panel should show a configurable threshold based on brightness percentage. The panel is in Home Assistant's IoT view."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - See whether the coffee machine is on (Priority: P1)

Wilson opens the IoT view and immediately sees a verdict: the coffee machine is **on** or **off**, without reading a graph or a raw voltage.

**Why this priority**: The whole point of the panel is a single glanceable answer. Without the verdict there is nothing to act on.

**Independent Test**: Open the IoT view, cover and uncover the light path, and confirm the verdict flips and matches the physical machine state.

**Acceptance Scenarios**:

1. **Given** the machine is running, **When** Wilson opens the IoT view, **Then** the panel shows "Coffee machine: On".
2. **Given** the machine is off, **When** Wilson opens the IoT view, **Then** the panel shows "Coffee machine: Off".
3. **Given** the verdict is displayed, **When** Wilson looks at the panel, **Then** the verdict is text, not colour alone, so it reads correctly for colour-blind users.

---

### User Story 2 - Turn the machine on or off from the panel (Priority: P1)

Wilson presses On or Off in the panel and the physical button gets pressed by the servo. The panel then reflects the result of that action.

**Why this priority**: The panel is an action-feedback control, not a dashboard-only readout. Action and feedback are the same feature.

**Independent Test**: Press On with the servo arm clear, observe the press cycle complete, then confirm the verdict updates to On.

**Acceptance Scenarios**:

1. **Given** the machine is off, **When** Wilson presses On, **Then** the servo performs one press cycle and the verdict becomes On.
2. **Given** the machine is on, **When** Wilson presses Off, **Then** the servo performs one press cycle and the verdict becomes Off.
3. **Given** a press cycle is running, **When** Wilson presses again, **Then** the second press is ignored rather than queued.
4. **Given** the device is unreachable, **When** Wilson presses On, **Then** the panel shows that the action failed instead of a false success.

---

### User Story 3 - Set the brightness threshold (Priority: P2)

Wilson sets the brightness percentage at which the panel decides the machine is on, and the panel uses that value immediately.

**Why this priority**: Room light varies; a fixed cutoff would give wrong verdicts. The threshold is what makes the verdict trustworthy.

**Independent Test**: Set the threshold to a value clearly above and clearly below the current brightness and confirm the verdict follows.

**Acceptance Scenarios**:

1. **Given** the threshold is 40 %, **When** brightness reads 55 %, **Then** the verdict is On.
2. **Given** the threshold is 40 %, **When** brightness reads 20 %, **Then** the verdict is Off.
3. **Given** Wilson changes the threshold, **When** the change is saved, **Then** the verdict re-evaluates without restarting anything.
4. **Given** the threshold control exists, **When** Wilson uses it, **Then** it is restricted to 0-100 % in sensible steps.

---

### User Story 4 - Everything lives in the IoT view (Priority: P3)

The verdict, the On/Off actions and the threshold all sit together on the Home Assistant **IoT** dashboard.

**Why this priority**: Grouping is usability, not capability. It matters, but the feature works without it.

**Independent Test**: Open the IoT view and confirm all three controls are present on one screen.

**Acceptance Scenarios**:

1. **Given** the IoT view is open, **When** Wilson looks at it, **Then** verdict, On/Off actions and threshold appear together.
2. **Given** the panel is added, **When** Wilson opens it on a phone, **Then** the layout is readable without zooming.

---

### Edge Cases

- Brightness hovers exactly at the threshold, oscillating between On and Off: the verdict needs hysteresis, not a bare comparison.
- The coffee machine is switched on manually at the machine, not from the panel: the verdict must still be correct if brightness is the signal.
- The light sensor is offline: the verdict must show "unknown" rather than a stale On or Off.
- The servo device is offline but the light sensor is fine: the verdict can still be shown, but the actions must be disabled.
- Someone unplugs the light sensor mid-session: the panel must not keep the last value as if it were current.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The panel MUST show a single verdict for the coffee machine, expressed as On or Off.
- **FR-002**: The panel MUST provide an action to turn the machine on and an action to turn the machine off, both of which trigger one servo press cycle.
- **FR-003**: The verdict MUST update as a result of an action taken from the panel, so the panel reflects what it just did.
- **FR-004**: The panel MUST expose a configurable threshold, expressed as a brightness percentage between 0 and 100.
- **FR-005**: The verdict MUST be derived by comparing current brightness percentage against the configured threshold.
- **FR-006**: The verdict MUST use hysteresis so a value hovering at the threshold does not flip repeatedly.
- **FR-007**: The threshold MUST persist across reboots of the light sensor and restarts of Home Assistant.
- **FR-008**: The panel MUST live in the Home Assistant IoT view.
- **FR-009**: The panel MUST show an unknown state when the brightness source is unavailable.
- **FR-010**: The panel MUST disable the On and Off actions when the servo device is unavailable.
- **FR-011**: The verdict MUST be readable as text, not conveyed by colour alone.

*Example of marking unclear requirements:*

- **FR-012**: The verdict MUST be based on [NEEDS CLARIFICATION: brightness is a proxy. Is the machine's own indicator light the intended signal, or should the panel trust the last action it took?]

### Key Entities

- **Verdict**: On, Off, or Unknown. Derived, not stored.
- **Threshold**: A brightness percentage, 0-100, set by the user, persisted.
- **Action**: On or Off, each mapping to one servo press cycle.
- **Brightness reading**: Percentage reported by the light sensor every ten seconds.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Wilson can tell the machine's state from the IoT view in under three seconds, without opening history or a graph.
- **SC-002**: A press from the panel completes and the verdict settles within three seconds.
- **SC-003**: The verdict matches the physical machine state in at least 9 out of 10 checks across a normal day.
- **SC-004**: The verdict never oscillates more than once per minute while room lighting is stable.

## Assumptions

- Both devices stay on the same Wi-Fi network and remain reachable from Home Assistant.
- Brightness percentage is already calibrated to the measured 0.02-0.70 V range of the divider.
- The servo press cycle is a fixed motion, so the panel can only command a press, not observe the machine's power state directly.
- A single coffee machine and a single light sensor serve this panel.
