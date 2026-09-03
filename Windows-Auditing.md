# Windows Auditing

Service Guardian works without registry auditing, but actor attribution is richer when Security event `4657` is available.

| Source | What it can establish | Limitation |
| --- | --- | --- |
| Security `4657` | Registry modification and possibly process name | Needs audit policy, object auditing/SACL, and log access |
| System `7040` | Service start type changed | Usually no executable |

## Preconditions

Windows typically needs both the Registry advanced audit policy and auditing on each relevant service registry key. Follow your organization’s Group Policy/security baseline; broad registry auditing can generate heavy log volume, so scope it carefully.

```powershell
.\svcguardian.ps1 doctor
```

`SecurityLogReadable : True` only means the query succeeded. It does not prove object auditing is configured or a useful event exists.

Inspect candidates:

```powershell
Get-WinEvent -FilterHashtable @{
  LogName = 'Security'; Id = 4657
  StartTime = (Get-Date).AddHours(-1)
} -ErrorAction Stop | Select-Object -First 20 TimeCreated, Id, Message

Get-WinEvent -FilterHashtable @{
  LogName = 'System'; ProviderName = 'Service Control Manager'; Id = 7040
  StartTime = (Get-Date).AddHours(-1)
} | Select-Object TimeCreated, Id, Message
```

Matching is imperfect: the 24-hour event may be unrelated, a management host may obscure the upstream actor, English labels may fail on localized Windows, retention may expire evidence, and missing attribution does not mean no change occurred. Preserve native events and corroborate them for incident response.
