<p align="center"><img src="assets/cyber-legends-official-logo.png" alt="Cyber Legends official logo" width="260"></p>

# Backup and Recovery Auditor

Audit backup frequency, encryption, offsite copies and restore testing.

Part of the Cyber Legends GitHub expansion (audits). Offline, Python 3.10+,
standard library only. No network calls, no telemetry, no data leaves your machine.

![Workflow](assets/workflow.svg)

## Quick start

```bash
python3 src/backup_recovery_auditor.py --input examples/sample.json
python3 src/backup_recovery_auditor.py --input examples/failing.json --fail-under 90
python3 -m unittest discover -s tests -v
```

## Checks

| Field | Expected | Severity | Finding |
|---|---|---|---|
| `backup_age_hours` | <= `24` | critical | Last backup too old |
| `encrypted` | == `True` | high | Backups not encrypted |
| `offsite_copies` | >= `1` | high | No offsite copy |
| `restore_test_age_days` | <= `90` | high | Restore test overdue |
| `immutable_copies` | >= `1` | medium | No immutable backup copy |

## Output

JSON with `score` (0-100), `grade` (`pass` >= 90, `review` >= 70, else `fail`),
`checks`, `passed`, and `findings` (field, severity, message, expected, actual).
Missing fields fail their check rather than being silently skipped.

## Examples

- `examples/sample.json` - passing evidence
- `examples/failing.json` - one control missing, for CI gate testing

## Limitations

This tool checks the evidence values you supply; it does not collect evidence
from live systems and is not legal, audit or compliance advice. Verify findings
against your own policies and qualified reviewers before acting.

## License and security

MIT - see [LICENSE](LICENSE). Vulnerability reporting: [SECURITY.md](SECURITY.md).

Cyber Legends, Lahore - https://cyberlegends.org - info@cyberlegends.org
Imagin The Possibility
