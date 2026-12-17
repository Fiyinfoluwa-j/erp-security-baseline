# A-06: SAP HANA: restrict critical system privileges

| | |
|---|---|
| Control area | A. Roles and authorizations |
| Platform | SAP HANA |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.2, not yet lab-tested |

## Setting

- Grant the following system privileges only through named administrator roles, each with an owner: USER ADMIN, ROLE ADMIN, DATA ADMIN, INIFILE ADMIN, AUDIT ADMIN, TRACE ADMIN and CATALOG READ.
- Grant privileges through roles, not directly to users, so that a review can see who holds what and why.
- Do not give application users the right to grant privileges to others (WITH ADMIN OPTION or WITH GRANT OPTION) unless the application requires it.
- Review the holders every quarter.

## Why it matters

These privileges let a user create users, read or change any data definition, change database configuration or switch off auditing. A compromised account that holds them controls the database under the ERP system.

## How to test

1. Run: SELECT GRANTEE, GRANTEE_TYPE, PRIVILEGE, IS_GRANTABLE FROM SYS.GRANTED_PRIVILEGES WHERE PRIVILEGE IN ('USER ADMIN','ROLE ADMIN','DATA ADMIN','INIFILE ADMIN','AUDIT ADMIN','TRACE ADMIN','CATALOG READ'); in each database.
2. Compare the grantees with the approved administrator list.
3. Expected result: every grantee is an approved administrator role or user.

## Evidence to keep

Query output with date; approved list signed by the reviewer.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-05 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(4)(ii)(B), §164.312(a)(1) |
| HHS HPH Cybersecurity Performance Goals | Separate user and privileged accounts |

## Known side effects

Monitoring and backup tools may need some of these privileges, such as CATALOG READ. Give each tool its own user with the smallest set that works, and record why.

## Rollback

Re-grant the privilege to the affected role and record the exception.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.2 | First draft |
