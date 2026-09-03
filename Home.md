# Service Guardian

Service Guardian is a local-first Windows service watchdog for developers. It detects startup-type configuration drift, can restore configured values, attempts to identify what changed them, and records a local audit timeline.

The MVP is a single PowerShell script with no backend, agent installation, telemetry, or network dependency.

## Recommended reading sequence

The operator guide is intentionally ordered from safe setup through diagnosis:

1. [[Getting Started]] — establish and inspect an isolated policy.
2. [[Core Concepts]] — understand baselines, drift, repair, and evidence.
3. [[Command Reference]] — learn every command and parameter.
4. [[Configuration]] — manage policy files and service names safely.
5. [[Monitoring and Repair]] — progress from detection to enforcement.
6. [[Timeline and Attribution]] — interpret and export recorded events.
7. [[Windows Auditing]] — improve actor attribution where appropriate.
8. [[Security Model]] — secure elevated execution and local evidence.
9. [[Troubleshooting]] — diagnose common operational failures.

Contributors can then continue with [[Architecture]], [[Development Guide]], and [[Roadmap]]. [[Scope and Limitations]] and [[FAQ]] are available as reference pages at any point.

## Typical workflow

```powershell
.\svcguardian.ps1 init
.\svcguardian.ps1 status
.\svcguardian.ps1 protect ssh-agent
.\svcguardian.ps1 check
.\svcguardian.ps1 check -Repair
.\svcguardian.ps1 timeline -Format markdown
```

## Documentation map

| Audience | Pages |
| --- | --- |
| New users | [[Getting Started]], [[Core Concepts]], [[FAQ]] |
| Operators | [[Command Reference]], [[Monitoring and Repair]], [[Timeline and Attribution]], [[Troubleshooting]] |
| Administrators | [[Configuration]], [[Windows Auditing]], [[Security Model]] |
| Contributors | [[Architecture]], [[Development Guide]], [[Roadmap]] |

## Defaults

| Item | Default |
| --- | --- |
| Configuration | `%ProgramData%\ServiceGuardian\config.json` |
| Timeline | `%ProgramData%\ServiceGuardian\timeline.jsonl` |
| Watch interval | 10 seconds |
| Default command | `status` |
| License | MIT |

> [!CAUTION]
> `watch` continuously runs checks **with repair enabled**. Review `status` first and use an Administrator shell.

Service Guardian protects only `Automatic`, `Manual`, and `Disabled` startup types. It does not protect running state, delayed automatic start, recovery actions, dependencies, or binary paths. See [[Scope and Limitations]].
