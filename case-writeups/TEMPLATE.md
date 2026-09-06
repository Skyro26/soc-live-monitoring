# Case: <Alert name> — <Verdict>

| Field | Value |
|---|---|
| Alert ID | |
| Date / time (UTC) | |
| Severity | |
| Affected host | |
| Affected user | |
| Final verdict | TP / FP / Escalated |
| MITRE ATT&CK | |

## Alert Summary

What fired, and what the detection logic matched on.

## Investigation

### 1. Initial context
Host role, user privilege level, whether the activity is normal for this asset.

### 2. Indicator enrichment

| Indicator | Type | Source | Verdict |
|---|---|---|---|
| | IP / domain / hash / URL | VirusTotal / AbuseIPDB / urlscan | |

### 3. Log pivots
What you searched for beyond the alert, and what you found. Include the actual
query or filter used.

### 4. Timeline

| Time (UTC) | Event | Evidence source |
|---|---|---|
| | | |

## Verdict and Reasoning

State the verdict, then the evidence chain that supports it. If you escalated,
say what a Tier 2 analyst needs to do next and why you could not do it yourself.

## Containment / Response Recommended

What you would do or did — isolate host, block indicator, reset credentials,
submit hash to blocklist.

## Indicators of Compromise

```
<one per line, defanged: hxxp://, 203.0.113[.]10>
```

## Screenshots

![Alert detail](../images/CASE-alert-detail.png)
