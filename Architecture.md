# Architecture

Service Guardian is a monolithic PowerShell CLI by design. Functions in `svcguardian.ps1` are composed by a final command dispatcher.

```text
CLI parameters
     |
     v
JSON policy → service registry inspection → OK / Drift / Missing
                                           |             |
                            optional repair +             +→ JSONL timeline
                                           |
                                           +→ Windows event lookup
```

## Components

| Area | Functions | Responsibility |
| --- | --- | --- |
| Environment | `Get-IsAdministrator`, `Ensure-ParentDirectory` | Privilege/storage helpers |
| Serialization | `ConvertTo-PlainHashtable`, config read/write | Mutable JSON policy |
| Defaults | `New-DefaultConfig` | Discover candidates and capture baselines |
| Registry | registry path/get/set functions | Map startup values |
| Attribution | `Get-RecentServiceChangeActor` | Security/System event lookup |
| Timeline | timeline read/write functions | Append/read JSONL |
| Policy view | `Get-PolicyRows` | Classify expected versus actual |
| Commands | `Invoke-*` and final `switch` | User workflows and dispatch |

## Behavior matrix

| Command | Config write | Registry read | Registry write | Event-log read | Timeline write |
| --- | --- | --- | --- | --- | --- |
| `init` | Yes | Yes | No | No | No |
| `protect` | Yes | Usually | No | No | No |
| `status` | No | Yes | No | No | No |
| `check` | No | Yes | No | For drift | For exceptions |
| `check -Repair` | No | Yes | For drift | For drift | For exceptions |
| `watch` | No | Repeated | For drift | For drift | For exceptions |
| `timeline` | No | No | No | No | No |
| `doctor` | No | No | No | Yes | No |

## Design notes

- Direct registry access keeps startup mapping simple but makes repair security-sensitive.
- JSON objects are recursively converted to hashtables so dynamic service-name keys can be assigned.
- Attribution degrades gracefully; core config, timeline, and registry errors remain terminating.
- Timeline is append-only from the app perspective and has no database or transport.
- There is no file locking. Config replacement is not an atomic temp-file rename. Run one writer per path.

Future seams include a module, service host, policy validation, stronger event correlation, Event Viewer/ETW integration, and bundle export. See [[Roadmap]].
