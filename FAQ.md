# Frequently Asked Questions

## Does it start a stopped service?

No. It protects startup configuration, not current running state.

## Is `check` safe without Administrator rights?

Without `-Repair`, it does not change a service. It still reads registry/event data and appends exception events, subject to file/log permissions.

## Is `watch` read-only?

No. It always invokes repair-enabled checks. Schedule `check` for detection-only polling.

## Why did `init` choose a different value from source defaults?

Initialization records each installed candidate’s **current** startup type; the hard-coded candidate values are not imposed.

## Can policy precede installation?

Yes. Supply `-StartupType` explicitly. The service remains `Missing` until installed.

## Can I remove an entry?

There is no `unprotect` yet. Stop watchers, edit the JSON carefully, remove the service property, and run `status`.

## Why is attribution unavailable?

Security/4657 usually needs audit policy and auditing on the key. Access, retention, localization, and weak time correlation also matter. System/7040 may confirm change without an executable.

## Does `doctor` prove attribution works?

No. It shows only that a Security/4657 query succeeded, not that audit configuration or matching data exists.

## Can I use several policies?

Yes—pass different `-Config` paths and separate `-Timeline` paths if histories must not mix.

## Is the timeline forensic evidence?

It is useful diagnostics, but unsigned plaintext with best-effort attribution. Corroborate it.

## Does it send telemetry?

No. The current MVP has no network calls, backend, or telemetry.
