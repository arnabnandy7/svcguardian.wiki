# Configuration

## Schema

Default: `%ProgramData%\ServiceGuardian\config.json`.

```json
{
  "version": 1,
  "services": {
    "LxssManager": {
      "startupType": "Manual",
      "description": "Windows Subsystem for Linux Manager"
    }
  }
}
```

| Field | Meaning |
| --- | --- |
| `version` | Schema marker; currently `1` |
| `services` | Object keyed by internal Windows service name |
| `startupType` | `Automatic`, `Manual`, or `Disabled` |
| `description` | Informational string/null; not used for matching |

An absent/blank file is treated as an empty version 1 policy except that `init` creates it. A missing `services` property is normalized to an empty map.

## Safe management

Prefer `protect`, which validates the startup type and writes JSON. Before manual edits, stop `watch`, back up the file, preserve the object shape, and run `status` afterward. Full schema validation is not implemented.

Use the `Name` returned by `Get-Service`, not the friendly display name:

```powershell
Get-Service | Where-Object DisplayName -Like '*Docker*' |
  Select-Object Name, DisplayName, Status
```

## Mapping

| Policy | Registry `Start` |
| --- | --- |
| `Automatic` | `2` |
| `Manual` | `3` |
| `Disabled` | `4` |

Boot/system values `0` and `1` are unsupported. Delayed automatic start uses additional data and is not modeled.

## Multiple policies

```powershell
.\svcguardian.ps1 status -Config .\policies\laptop.json `
  -Timeline .\logs\laptop.jsonl
```

Parent directories are created on writes. Secure custom locations: modifying a config changes what a later elevated repair enforces.
