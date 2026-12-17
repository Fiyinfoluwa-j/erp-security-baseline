# A-05: SAP HANA: deactivate the SYSTEM user after setup

| | |
|---|---|
| Control area | A. Roles and authorizations |
| Platform | SAP HANA |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.2, not yet lab-tested |

## Setting

- Create named database administrator users, each with only the privileges its owner needs.
- Then deactivate the SYSTEM user in the system database and in every tenant database (ALTER USER SYSTEM DEACTIVATE USER NOW). Reactivate it only for tasks that require it, under the emergency process in C-01.
- Do not let applications or scripts connect as SYSTEM. Give each one its own technical user.

## Why it matters

SYSTEM has every privilege in the database, and its name is the same on every SAP HANA system, so attackers only need the password. A shared SYSTEM login also leaves no record of which person made a change.

## How to test

1. Run: SELECT USER_NAME, USER_DEACTIVATED, LAST_SUCCESSFUL_CONNECT FROM SYS.USERS WHERE USER_NAME = 'SYSTEM'; in the system database and in each tenant.
2. Review recent connections by SYSTEM in the audit trail (E-03).
3. Expected result: USER_DEACTIVATED = TRUE in every database, and no SYSTEM connections outside approved emergency sessions.

## Evidence to keep

Query output for each database, with date; the list of named administrator users and their owners.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-01, PR.AA-05 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(a)(1), §164.312(a)(2)(i) |
| HHS HPH Cybersecurity Performance Goals | Separate user and privileged accounts, Unique credentials |

## Known side effects

SAP Business One installations and some tools were set up to connect as SYSTEM. Before deactivating it, check the administrator's guide for your Business One version and move each connection to its own database user.

## Rollback

ALTER USER SYSTEM ACTIVATE USER NOW, run by another administrator user, for a recorded period.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.2 | First draft |
