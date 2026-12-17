# A-03: Restrict critical authorizations to named administrator roles

| | |
|---|---|
| Control area | A. Roles and authorizations |
| Platform | SAP S/4HANA (ABAP) |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Grant the following only through named administrator roles, each with an owner:
  - Table maintenance for all table groups: S_TABU_DIS with ACTVT = 02 and DICBERCLS = *.
  - Debugging with change (debug and replace): S_DEVELOP with OBJTYPE = DEBUG and ACTVT = 02. In production, no one holds this outside an emergency ID.
  - User administration: S_USER_GRP with ACTVT = 01 or 02, and role and profile maintenance (S_USER_AGR, S_USER_PRO).
  - Running any program or function remotely: S_RFC with RFC_NAME = *.
- Review the list of holders every quarter.

## Why it matters

These authorizations let a user bypass the business controls built into SAP. Table maintenance can change data directly, debug and replace can change values in memory while a transaction runs, and user administration can grant any other access. Auditors and attackers look for them first.

## How to test

1. In SUIM (report RSUSR002), search by authorization values for each entry above.
2. Compare the users found with the approved administrator list.
3. Expected result: every holder is on the approved list, and no one holds debug and replace in production except locked emergency IDs.

## Evidence to keep

RSUSR002 output for each value; the approved administrator list with the reviewer's sign-off and date.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-05 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(4)(ii)(B), §164.312(a)(1) |
| HHS HPH Cybersecurity Performance Goals | Separate user and privileged accounts |

## Known side effects

Support staff who used table maintenance for routine fixes will need a narrower role (specific table groups through S_TABU_DIS, or specific tables through S_TABU_NAM) or a maintenance view.

## Rollback

Grant the narrower role, or a time-limited emergency ID under C-01, while the role is fixed.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
