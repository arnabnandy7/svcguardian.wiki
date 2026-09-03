# Core Concepts

## Policy and baseline

A JSON policy maps internal service names to expected startup types. `init` and `protect` without `-StartupType` use observed state as a conservative baseline.

## Drift states

Registry values `2`, `3`, and `4` map to `Automatic`, `Manual`, and `Disabled`.

| State | Meaning | Repair behavior |
| --- | --- | --- |
| `OK` | Expected and actual match | None |
| `Drift` | Values differ | Restored when repair is enabled |
| `Missing` | Service registry key is absent | Logged; never installed |

## Detection versus enforcement

- `status` observes without recording events.
- `check` observes and records exceptions.
- `check -Repair` restores drift and records it.
- `watch` repeats repair-enabled checks indefinitely.

## Timeline and attribution

Every detected exception becomes one JSON object appended to a JSONL file. Repeated checks can create repeated events. For drift, the script searches the previous 24 hours for Security event `4657`, then System event `7040`, then reports attribution unavailable. This is a lead, not proof.

## Failure model

Strict mode and stop-on-error behavior expose malformed files, inaccessible paths, and failed registry operations. Work is sequential, so a failure can occur after earlier operations succeeded.
