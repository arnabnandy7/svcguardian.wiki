# Command Reference

## Syntax

```powershell
.\svcguardian.ps1 [command] [name] `
  [-StartupType Automatic|Manual|Disabled] `
  [-Config <path>] [-Timeline <path>] `
  [-IntervalSeconds <integer>] [-Format text|json|markdown] [-Repair]
```

The default command is `status`.

## Parameters

| Parameter | Default | Purpose |
| --- | --- | --- |
| `Command` | `status` | `init`, `protect`, `status`, `check`, `watch`, `timeline`, or `doctor` |
| `Name` | — | Internal service name for `protect` |
| `StartupType` | — | `Automatic`, `Manual`, or `Disabled` |
| `Config` | `%ProgramData%\ServiceGuardian\config.json` | Policy path |
| `Timeline` | `%ProgramData%\ServiceGuardian\timeline.jsonl` | Event path |
| `IntervalSeconds` | `10` | Watch interval; minimum 2 |
| `Format` | `text` | Timeline output format |
| `Repair` | Off | Enables repair for `check`; ignored elsewhere |

## Commands

### `init`

Creates version 1 config when none exists. It samples installed candidate services and records current startup types. If config exists, it does nothing—there is no merge or overwrite.

### `protect`

```powershell
.\svcguardian.ps1 protect <service-name> [-StartupType <type>]
```

Adds or replaces one entry. Without a type, the service must exist with a supported value. With a type, policy may precede installation. Description comes from the display name when available.

### `status`

Displays `Service`, `Expected`, `Actual`, `State`, and `Description`. It writes no timeline event.

### `check`

Detects missing services and drift. Drift is recorded as `detected`; with `-Repair`, an elevated shell is required and a successful write is recorded as `restored`. Missing services are recorded with action `none` and are never installed.

### `watch`

Runs until Ctrl+C and invokes a **repair-enabled** check every interval. It has no detection-only mode.

### `timeline`

Reads all nonblank JSONL records. `json` emits an array, `markdown` emits a report/table, and `text` emits one line per event. `-Config` is irrelevant to rendering.

### `doctor`

Reports elevation, configured paths and existence, and whether the Security/4657 query succeeds. A readable log does not prove auditing or matching events are present.

## Error behavior

There is no custom exit-code contract. Parameter validation and PowerShell terminating errors handle invalid input, malformed files, inaccessible storage, and failed registry writes.
