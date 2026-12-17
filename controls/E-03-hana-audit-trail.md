# E-03: SAP HANA: turn on auditing for security-relevant actions

| | |
|---|---|
| Control area | E. Logging and monitoring |
| Platform | SAP HANA |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.2, not yet lab-tested |

## Setting

- Turn on auditing (global_auditing_state = true in the auditing configuration).
- Create audit policies that record at least: user and role changes; grants and revokes of privileges; changes to the database configuration; changes to audit policies; all actions by SYSTEM and other administrator users; and failed logons.
- Write the audit trail to a target outside the database where administrators cannot change it, such as syslog forwarded to the central log store in E-02, or keep the internal audit table and export it daily.
- Restrict who can read or delete the audit trail.

## Why it matters

Without database auditing, nobody can tell who created a user, granted a privilege or changed a setting under the ERP system. Attackers who reach the database often grant themselves privileges first.

## How to test

1. Check the setting: SELECT * FROM SYS.M_INIFILE_CONTENTS WHERE KEY = 'global_auditing_state';
2. List the active policies: SELECT * FROM SYS.AUDIT_POLICIES;
3. In the lab, create a test user, grant it a role and fail a logon. Find each action in the audit trail and in the central log store.
4. Expected result: auditing on; the policies above active; every test action recorded in both places.

## Evidence to keep

Query output; test actions in the audit trail and the central store.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.PS-04, DE.CM-03 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(b), §164.308(a)(1)(ii)(D) |
| HHS HPH Cybersecurity Performance Goals | Centralized log collection, Detect and respond to relevant threats |

## Known side effects

Auditing every statement fills disk quickly. Audit the actions above, not all data reads, and check the size of the audit trail weekly at first.

## Rollback

Narrow a policy that produces too much data; do not switch auditing off.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.2 | First draft |
