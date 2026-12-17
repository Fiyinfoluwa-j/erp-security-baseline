# E-01: Turn on the SAP Security Audit Log and keep a copy off the system

| | |
|---|---|
| Control area | E. Logging and monitoring |
| Platform | SAP S/4HANA (ABAP) |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Activate the Security Audit Log (profile parameter rsau/enable = 1, and an active configuration in transaction SM19 or RSAU_CONFIG).
- Record at least: failed logons, RFC logons and calls, user master changes, debugging with change, changes to critical tables, and starts of critical transactions and reports.
- Record all events for emergency IDs (C-01) and for the standard users in A-02.
- Send the log to a central store outside the SAP system, where SAP administrators cannot change it, and keep it for the period your record-retention policy sets.

## Why it matters

Without the audit log, nobody can tell after an incident who logged on, what they changed or what data they read. Detection playbooks P-1 to P-3 depend on it.

## How to test

1. Check the parameter in RZ11 and the active filters in SM19 or RSAU_CONFIG.
2. In the lab, cause each recorded event: a failed logon, an RFC logon, a user change, a debug-and-replace step. Find each in SM20 or RSAU_READ_LOG, and then in the central store.
3. Expected result: every test event appears in both places, with the correct user and time.

## Evidence to keep

Filter configuration export; test events in both logs.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.PS-04, DE.CM-03 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(b), §164.308(a)(1)(ii)(D) |
| HHS HPH Cybersecurity Performance Goals | Centralized log collection, Detect and respond to relevant threats |

## Known side effects

Recording every event for every user produces large logs. Start with the events above and grow from there. Check disk space for the local audit files.

## Rollback

Narrow the filters if disk space runs low; do not switch the log off.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
