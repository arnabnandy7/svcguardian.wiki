# Development Guide

The project favors a small, inspectable implementation. Keep changes focused, preserve detection-only behavior for `check`, avoid unnecessary dependencies, and treat registry writes as safety-sensitive.

## Setup and parse check

Use Windows with PowerShell 7 or Windows PowerShell 5.1.

```powershell
$parseErrors = $null
[System.Management.Automation.Language.Parser]::ParseFile(
  (Resolve-Path .\svcguardian.ps1), [ref]$null, [ref]$parseErrors
) | Out-Null
if ($parseErrors.Count -gt 0) { $parseErrors; exit 1 }
```

## Safe smoke test

```powershell
$configPath = Join-Path $PWD '.tmp\config.json'
$timelinePath = Join-Path $PWD '.tmp\timeline.jsonl'
.\svcguardian.ps1 init -Config $configPath -Timeline $timelinePath
.\svcguardian.ps1 status -Config $configPath -Timeline $timelinePath
.\svcguardian.ps1 check -Config $configPath -Timeline $timelinePath
.\svcguardian.ps1 timeline -Format markdown `
  -Config $configPath -Timeline $timelinePath
```

Avoid `-Repair` and `watch` against real services unless the system change is intended.

## Test matrix

| Case | Expected |
| --- | --- |
| Missing/blank config | Empty-policy behavior |
| `init` twice | Second run unchanged |
| Protect installed service without type | Observed value captured |
| Protect absent service without type | Clear error |
| Protect absent service with type | Policy created |
| Matching service | `OK`; no event |
| Drift without repair | `detected`; no write |
| Repair while non-admin | Clear terminating error |
| Missing service | `service_missing` / `none` |
| Malformed JSON | Visible terminating error |
| Interval below 2 | Validation error |

Drift/repair cases need controlled Windows fixtures or mocks.

## Change checklist

- Check compatibility with both supported PowerShell families.
- Update parameters, help, README, and wiki together.
- Review normal, missing, drift, and permission-denied paths.
- Consider config/timeline backward compatibility and sensitive output.
- Include output/screenshots for CLI presentation changes.
- State Administrator requirements in the pull request.

Use short imperative commits. Follow `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SECURITY.md` in the source repository.
