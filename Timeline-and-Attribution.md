# Timeline and Attribution

The default timeline is `%ProgramData%\ServiceGuardian\timeline.jsonl`. Each line is an independent JSON object.

```json
{"timestamp":"2026-07-07T02:20:00.0000000+05:30","event":"startup_type_drift","service":"LxssManager","expectedStartupType":"Manual","actualStartupType":"Disabled","action":"restored","actor":{"source":"Security/4657","value":"C:\\Program Files\\Example\\tool.exe"}}
```

## Fields

| Field | Meaning |
| --- | --- |
| `timestamp` | Local ISO 8601 timestamp with offset |
| `event` | `startup_type_drift` or `service_missing` |
| `service` | Internal service name |
| `expectedStartupType` / `actualStartupType` | Compared values |
| `action` | `detected`, `restored`, or `none` |
| `actor.source` | `Security/4657`, `System/7040`, or `Unavailable` |
| `actor.value` | Process path or explanatory fallback |

## Attribution algorithm

For drift, Service Guardian searches the preceding 24 hours:

1. Security/4657 events whose message references the service registry path; extract `Process Name:`.
2. Service Control Manager System/7040 events containing the service name.
3. Record attribution as unavailable.

The first pipeline match is used without explicit sort or tight timestamp correlation. Localized message text may not match English regular expressions. Treat actor data as an investigative lead, not proof.

## Export and processing

```powershell
.\svcguardian.ps1 timeline -Format text
.\svcguardian.ps1 timeline -Format json > timeline.json
.\svcguardian.ps1 timeline -Format markdown > timeline.md

Get-Content $env:ProgramData\ServiceGuardian\timeline.jsonl |
  ForEach-Object { $_ | ConvertFrom-Json } |
  Where-Object event -eq 'startup_type_drift'
```

One malformed nonblank line terminates built-in export. Markdown values are not escaped for pipes/newlines. Review and redact paths/user details before publishing.
