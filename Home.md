# Aegis v2 documentation

These pages describe v0.3 (currently v0.3.0). Where a page mentions
something later releases will add, it says so and links to the
[roadmap](Roadmap).

## Getting started

- [Overview](Overview): what Aegis is, and the words the rest of the
  docs use.
- [Installation](Installation): install the RPMs, start the daemon,
  remove it again.
- [Preflight](Preflight): every host check `aegisctl preflight` runs,
  and how to fix each one.

## Running it

- [Configuration](Configuration): every setting in
  `/etc/aegis-v2/config.toml` and the allowlist drop-ins.
- [Scoring](Scoring): the weights, decay, thresholds, and how to
  baseline a host in audit mode.
- [Honeypot mode](Honeypot-mode): watching a quarantined tree talk to a
  fake internet, and what it leaves in the incident.
- [Incidents](Incidents): what an incident is, where it lives, and
  how to read one.
- [Telemetry](Telemetry): the journald, JSON-lines and OTLP outputs,
  field by field.
- [aegisctl](aegisctl): every command, flag and exit code.
- [SELinux](SELinux): the `aegisd_t` and `aegis_honeypot_t` domains
  and the one boolean.

## Knowing its limits

- [Threat model](Threat-model): what Aegis sees, what it can't, and
  the known gaps.
- [Troubleshooting](Troubleshooting): symptoms and fixes.
- [FAQ](FAQ): short answers to common questions.

## Working on Aegis

- [Architecture](Architecture): the crates, probes and pipeline.
- [Development](Development): building, testing, the e2e harness.
- [Releasing](Releasing): versioning and cutting a release.
- [Roadmap](Roadmap): what's shipped, and what's planned after it.

---

From [`docs/README.md`](https://github.com/jamesconwaydev/aegis-v2/blob/v0.3.0/docs/README.md) at v0.3.0.
