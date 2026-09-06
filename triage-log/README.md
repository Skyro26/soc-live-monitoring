# Triage Log

One row per alert. Keep this as the single source of truth — every metric in the
main README should be recomputed from this file, not estimated.

The first row is a worked example showing the level of detail expected. Delete it
once you have your own entries.

## Column notes

- **verdict** — `TP`, `FP`, or `ESC` (escalated). Nothing else.
- **attack_technique** — MITRE ATT&CK ID, blank for false positives.
- **enrichment_summary** — the actual reputation scores you saw, with the source.
  "Looked malicious" is not a finding; "VT 14/89, AbuseIPDB 92" is.
- **close_reason** — the evidence that drove the decision, not a restatement of the
  alert name.
