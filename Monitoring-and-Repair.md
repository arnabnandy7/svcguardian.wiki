# Monitoring and Repair

## Recommended sequence

```text
Capture policy → Review status → Detect → Review timeline → Repair → Verify
```

```powershell
.\svcguardian.ps1 init
.\svcguardian.ps1 status
.\svcguardian.ps1 check
.\svcguardian.ps1 timeline -Format markdown
.\svcguardian.ps1 check -Repair
.\svcguardian.ps1 status
```

## Repair semantics

Repair writes `HKLM\SYSTEM\CurrentControlSet\Services\<name>\Start`. It never calls `Start-Service` or `Stop-Service`. Entries are repaired sequentially; if one fails, the command stops, earlier writes may have succeeded, and later entries may be unchecked.

## Privileges

- `status` and detection-only `check` normally require read access.
- `check -Repair` requires elevation when drift exists.
- `watch` should be elevated because it always enables repair.
- Attribution may require Security-log permission and auditing.
- Default paths must be writable when creating config/events.

## Continuous watch

```powershell
.\svcguardian.ps1 watch -IntervalSeconds 10
```

The foreground loop checks immediately, sleeps, and repeats until Ctrl+C. It is not an installed Windows Service. There is no lock, singleton protection, rotation, or retry policy. Avoid multiple processes sharing files.

For detection-only automation, schedule `check` rather than `watch`. Capture output and timeline data; there is not yet a dedicated drift exit code.

## Timeline growth

Exceptions are not deduplicated. A missing service generates an event on every iteration. Stop writers before externally archiving or rotating the file.
