## Purpose
This repository contains an embedded systems sketch for an Arduino Uno
that toggles the onboard LED (pin 13) each time a push button (pin 2) is
pressed. The project is intentionally small: its goal isn't the firmware
itself, but demonstrating a disciplined QA and collaboration workflow on
GitHub — logging issues, tracing root causes, and resolving them through
branches and Pull Requests — in a way that scales to larger, cross-domain
electronics projects.

## Wiring
| Arduino Pin | Component |
|---|---|
| Pin 2 | Push button (other leg to GND — uses internal `INPUT_PULLUP`, no external resistor needed) |
| Pin 13 | Onboard LED (no external wiring needed) |
| GND / 5V | Powered via USB from host machine |

## QA Process
Every defect or enhancement is logged as a GitHub Issue with:
- A **label** (Bug / Enhancement / Documentation / Chore) to categorize the type of work
- A **severity** rating (Critical / High / Medium / Low) to prioritize triage
- A **milestone** ("v1.0 Stability") to group issues toward a stable release

Fixes are made on a dedicated branch per issue (e.g. `fix/debounce-and-logging`),
opened as a Pull Request that references the issue number, and merged only
after testing evidence is recorded in the PR discussion. Lower-priority
items are left open with a proposed fix noted in a comment, rather than
force-closed just to clear the backlog.