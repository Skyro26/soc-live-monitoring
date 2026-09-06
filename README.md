# Live SOC Monitoring — Alert Triage on LetsDefend

Tier-1 alert triage across a live SOC monitoring environment: investigating queued
alerts, classifying true and false positives, and documenting the reasoning behind
every close decision.

> **Status:** In progress — alerts triaged: `__` / 150

---

## Objective

Tier-1 triage is where most SOC careers start, and it is judged less on tool skill
than on whether an analyst can justify a close decision. The goal here was to work a
real alert queue end to end, build a repeatable triage method, and keep an auditable
record of why each alert was closed the way it was.

## Environment

| Component | Detail |
|---|---|
| Platform | LetsDefend (SOC Analyst path) |
| Alert sources | EDR, email gateway, proxy, firewall, SIEM correlation |
| Enrichment tools | VirusTotal, AbuseIPDB, urlscan.io, WHOIS, MXToolbox |
| Reference framework | MITRE ATT&CK |

## Triage Methodology

Every alert is worked through the same six steps. Consistency matters more than speed
at Tier 1 — an inconsistent analyst produces an unreviewable queue.

1. **Read the alert, not the verdict.** Record rule name, severity, source and
   destination, timestamp, and what the detection logic actually matched on.
2. **Establish context.** Is the host a server or a workstation? Is the user
   privileged? Is the destination internal or external? Is this time of day normal
   for this user?
3. **Enrich the indicators.** Reputation lookups on every IP, domain, URL, and hash.
   Record the verdict *and* the source, since reputation changes over time.
4. **Pivot in the logs.** Look for what the alert did not tell you — process
   ancestry, preceding authentications, subsequent outbound connections.
5. **Decide and classify.** True positive, false positive, or escalate. Map the
   technique to MITRE ATT&CK where it is a true positive.
6. **Write the close reason.** One paragraph that another analyst could read in six
   months and understand without re-opening the case.

## Triage Log

The full log lives in [`triage-log/triage-log.csv`](triage-log/triage-log.csv).

| Alert ID | Date | Rule | Verdict | ATT&CK | Close reason |
|---|---|---|---|---|---|
| _fill in_ | _fill in_ | _fill in_ | TP / FP | Txxxx | _one line_ |

## Detailed Case Writeups

Alerts worth explaining in depth get their own writeup in
[`case-writeups/`](case-writeups/). Each follows the same template.

| Case | Alert type | Verdict | Writeup |
|---|---|---|---|
| _fill in_ | _fill in_ | _fill in_ | [link](case-writeups/) |

## Metrics

> Fill these in from your own triage log once you have a meaningful sample size.
> Do not estimate — every number here should be recomputed from the CSV.

| Metric | Value |
|---|---|
| Alerts triaged | `__` |
| True positives | `__` |
| False positives | `__` |
| Escalated to Tier 2 | `__` |
| Median time to close | `__` min |

## What I Learned

_Replace with your own observations. Strong answers here are specific — a detection
rule that was noisy and why, a pivot that changed your verdict, a case where your
first read was wrong._

- 
- 
- 

## Limitations

- LetsDefend alerts are curated for training and do not reflect the volume,
  ambiguity, or alert fatigue of a production queue.
- No access to endpoint agents for live response, so containment steps were
  documented rather than executed.
- Enrichment relies on free-tier API limits, so some lookups were done manually.

## Repository Structure

```
soc-live-monitoring/
├── README.md
├── triage-log/
│   ├── triage-log.csv          Full alert log, one row per alert
│   └── README.md
├── case-writeups/
│   ├── TEMPLATE.md             Copy this for each detailed case
│   └── README.md
└── images/                     Screenshots of alerts, enrichment, pivots
```
