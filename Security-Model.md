# Security Model

Service Guardian is local-first, but elevated enforcement is security-sensitive.

| Boundary | Risk | Control |
| --- | --- | --- |
| Config | Tampering changes what elevated repair enforces | Restrict write ACLs; review `status` |
| Script | Tampering executes code as caller | Use trusted checkout/releases; restrict writes |
| Timeline | Exposes paths and can be altered | Restrict access; redact; preserve native logs |
| Registry | Incorrect writes can impair services | Keep policy small; detect before repair |
| Event text | Untrusted content enters exports | Review before publishing/ingestion |

Use a non-elevated shell for reads where possible. Elevate only for intended repair or protected-log access. `watch` is repair-enabled.

The MVP does not sign, hash, or fully validate config. Anyone able to change it can influence later elevated writes. Do not use an untrusted-user-writable directory for an elevated watcher’s files.

Actor values may reveal usernames or installed software. The local plaintext timeline has no integrity seal and is not a forensic chain of custody. Attribution is best effort and should never be treated as a definitive accusation.

The current script contains no network calls, backend, auto-update, or telemetry.

Report vulnerabilities privately using the source repository’s `SECURITY.md`: email `arnab_nandy7@yahoo.com` with version/commit, platform, reproduction, impact, and redacted evidence. Security fixes target `main` while the project is pre-1.0.
