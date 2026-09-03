# Getting Started

This guide establishes a policy, checks it without making system changes, and then optionally enables repair.

## Requirements

- Windows
- PowerShell 7 or Windows PowerShell 5.1
- A local checkout
- Administrator rights when repairing service settings

## Try it with project-local data

```powershell
$configPath = Join-Path $PWD '.tmp\config.json'
$timelinePath = Join-Path $PWD '.tmp\timeline.jsonl'
.\svcguardian.ps1 init -Config $configPath -Timeline $timelinePath
.\svcguardian.ps1 status -Config $configPath -Timeline $timelinePath
```

`init` checks `LxssManager`, `com.docker.service`, `vmcompute`, and `sshd`, adds only installed services, and captures their **current** startup types.

## Add a service

Find its internal name with `Get-Service`. Capture its current type:

```powershell
.\svcguardian.ps1 protect ssh-agent -Config $configPath -Timeline $timelinePath
```

Or state policy explicitly:

```powershell
.\svcguardian.ps1 protect ssh-agent -StartupType Automatic `
  -Config $configPath -Timeline $timelinePath
```

An explicit type lets policy exist before installation. The service is reported missing until installed.

## Detect, review, and repair

```powershell
# Detection-only; exceptions are still appended to the timeline
.\svcguardian.ps1 check -Config $configPath -Timeline $timelinePath
.\svcguardian.ps1 timeline -Format markdown -Timeline $timelinePath

# Run from an Administrator shell after reviewing status
.\svcguardian.ps1 check -Repair -Config $configPath -Timeline $timelinePath
.\svcguardian.ps1 status -Config $configPath -Timeline $timelinePath
```

Repair writes the startup registry value but does not start or stop the service. Omit custom paths when ready to use the defaults under `%ProgramData%\ServiceGuardian`.

Next: [[Command Reference]] and [[Monitoring and Repair]].
