# Scope and Limitations

## Current capabilities

- Local versioned JSON policy
- Startup-type inspection and optional restoration
- Candidate-service discovery during initialization
- Missing-service and drift timeline events
- Foreground continuous enforcement
- Best-effort Windows-event attribution
- Text, JSON, and Markdown export
- Basic environment diagnostics

## Not currently supported

- Running/stopped service state
- Delayed automatic start or boot/system driver types
- Recovery actions, dependencies, accounts, binary paths, or ACLs
- Installing/uninstalling services or `unprotect`
- Deduplication, retention, rotation, locking, or atomic config writes
- Notifications, remote collection, backend, or telemetry
- Windows Service installation
- Stable drift exit codes
- Guaranteed attribution or full localization support
- Event Viewer/ETW integration
- Diagnostic bundle export

## Boundaries

The code depends on Windows identity APIs, registry, `Get-Service`, and `Get-WinEvent`; it is not cross-platform despite PowerShell 7 availability elsewhere.

It is not a replacement for Group Policy, desired-state/fleet management, EDR, or forensic tooling. Use it for a small reviewed workstation policy. Fleet enforcement, tamper resistance, centralized authorization, and compliance evidence require platforms designed for those guarantees.

The project is pre-1.0. Although config has a `version`, the implementation neither migrates nor rejects versions, so format compatibility is not yet guaranteed.
