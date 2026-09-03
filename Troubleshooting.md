# Troubleshooting

Start with:

```powershell
.\svcguardian.ps1 doctor
.\svcguardian.ps1 status
```

## Repair requires elevation

The check found drift under `-Repair`. Reopen PowerShell as Administrator, review `status`, and retry. Detection-only `check` does not write registry data.

## Service not found / status is Missing

Verify the internal name using `Get-Service`. Without `-StartupType`, `protect` requires an installed service. With an explicit type, it can create pre-install policy, but checks cannot install it. There is no `unprotect` command yet; stop watchers and carefully remove stale JSON entries.

## `Unknown(0)` or `Unknown(1)`

Boot/system driver types are outside the policy model. Do not force them into it; use tooling intended for drivers.

## Security log false or actor unavailable

Try an appropriate elevated context and verify audit policy plus per-key auditing. A readable log alone is insufficient. System/7040 normally confirms a change without naming an executable. See [[Windows Auditing]].

## Config JSON fails

```powershell
Get-Content .\path\config.json -Raw | ConvertFrom-Json | Out-Null
```

Restore valid JSON with a top-level `services` object. `init` will not overwrite an existing file.

## Timeline export fails

One malformed line stops parsing. Find it without modifying evidence:

```powershell
$lineNumber = 0
Get-Content .\path\timeline.jsonl | ForEach-Object {
  $lineNumber++
  try { $_ | ConvertFrom-Json -ErrorAction Stop | Out-Null }
  catch { Write-Warning "Invalid JSON at line $lineNumber" }
}
```

## Watch changes services or timeline grows rapidly

Stop with Ctrl+C. `watch` always repairs, and exceptions are not deduplicated. Inspect the exact policy, use one-time `check`, address stale missing entries, and rotate only while writers are stopped.

## Syntax validation

```powershell
$parseErrors = $null
[System.Management.Automation.Language.Parser]::ParseFile(
  (Resolve-Path .\svcguardian.ps1), [ref]$null, [ref]$parseErrors
) | Out-Null
$parseErrors
```
