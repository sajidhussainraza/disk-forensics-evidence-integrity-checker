<p align="center">
  <img src="assets/banner.svg" alt="Disk Forensics Evidence Integrity Checker banner" width="1280">
</p>

<h1 align="center">Disk Forensics Evidence Integrity Checker</h1>

<p align="center"><strong>Check declared disk-forensic evidence records for hashing, write-blocking, chain of custody, imaging logs and storage controls. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Evidence you cannot prove is evidence you cannot use. This tool turns a declared evidence item posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: digital forensics.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 disk_forensics_evidence_integrity_checker.py examples/sample-hardened.json
python3 disk_forensics_evidence_integrity_checker.py examples/sample-exposed.json --format json
python3 disk_forensics_evidence_integrity_checker.py examples/sample-critical.json --format csv --output report.csv
python3 disk_forensics_evidence_integrity_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "evidence_items": [
    {"id": "evidence-item-1", "criticality": "critical",
     "acquisition_hash_recorded": true, "write_blocker_used": false}
  ]
}
```

Each evidence item declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `acquisition_hash_recorded` | critical | 20 | No acquisition hash recorded |
| `write_blocker_used` | critical | 18 | Write blocker not used |
| `chain_of_custody_complete` | high | 16 | Chain of custody is incomplete |
| `verification_hash_matches` | high | 14 | Verification hash does not match |
| `imaging_log_saved` | medium | 10 | Imaging log not saved |
| `original_sealed_stored` | medium | 10 | Original media not sealed and stored |
| `timezone_documented` | medium | 6 | Timezone basis not documented |
| `analyst_notes_signed` | low | 6 | Analyst notes not signed |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
