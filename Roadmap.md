# Roadmap

These repository roadmap items are plans, not current behavior.

## Policy and CLI

- `unprotect` and `list-known`
- Recovery-option protection
- Better event correlation and audit-policy setup helpers
- Stronger policy validation and lifecycle management

## Packaging and operation

- PowerShell module and richer CLI
- Installable Windows Service mode
- Tray application
- Event Viewer integration
- ETW tracing

## Diagnostics

- BugDNA-style diagnostic bundle export
- Safer evidence collection and sharing

## Design questions

- Config migrations and compatibility
- Detection/enforcement separation
- Event deduplication, retention, and rotation
- Atomic/recoverable multi-service repair
- Timestamp/record-ID/localization-aware correlation
- Automation-friendly exit codes
- Signed installation, upgrades, removal, and service privilege boundary

Discuss major architecture, network, backend, or telemetry changes before implementation. Service-changing proposals should document dry-run behavior, privileges, failures, rollback, and test isolation. See [[Development Guide]].
