# F-01: Patch SAP flaws on CISA's exploited list first

| | |
|---|---|
| Control area | F. Patch priorities |
| Platform | SAP S/4HANA, SAP Business One, SAP HANA |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Each month, after SAP Security Patch Day (the second Tuesday), compare the new SAP security notes with CISA's Known Exploited Vulnerabilities (KEV) catalog.
- Apply the security note for any KEV-listed SAP flaw that affects your systems by the KEV due date or within 14 days, whichever is sooner.
- Apply other security notes by severity: Hot News and High within 30 days, others within 90 days.
- If a note cannot be applied in time, apply the workaround in the note and record the exception.

## Why it matters

KEV-listed flaws are ones attackers are already using. Small teams cannot apply every note at once, and ranking by real exploitation puts their effort where it matters most.

## How to test

1. List the SAP CVEs in the current KEV catalog.
2. Check the implementation status of the matching notes in SAP Solution Manager System Recommendations, SAP Focused Run, or transaction SNOTE.
3. Expected result: every KEV-listed note that applies is implemented within the deadline, or has a recorded workaround.

## Evidence to keep

KEV extract with date; note status report; exception records.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | ID.RA-01, PR.PS-02 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(1)(ii)(B) |
| HHS HPH Cybersecurity Performance Goals | Mitigate known vulnerabilities |

## Known side effects

Notes that need a kernel or support package update take longer and need testing. Plan a regular maintenance window.

## Rollback

Reverse the note in SNOTE where it allows; restore from backup for kernel changes.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
