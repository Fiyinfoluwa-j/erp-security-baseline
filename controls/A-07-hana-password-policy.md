# A-07: SAP HANA: set the password policy and lock after failed logons

| | |
|---|---|
| Control area | A. Roles and authorizations |
| Platform | SAP HANA |
| Priority | Priority 2 |
| Status | Draft v0.2, not yet lab-tested |

## Setting

- In the password policy section of the database configuration, set at least: minimal_password_length = 12 or more; maximum_invalid_connect_attempts = 5 or fewer; force_first_password_change = true; and a value for last_used_passwords so that old passwords cannot be reused.
- Apply the policy in the system database and in every tenant.
- Exempt technical users from password expiry only where the application requires it, and record each exemption.

## Why it matters

Without a lockout limit, an attacker who can reach the database port can try passwords without stopping. Short or reused passwords make that easier.

## How to test

1. Run: SELECT * FROM SYS.M_PASSWORD_POLICY; in each database and compare the values with the setting above.
2. In the lab, attempt six failed logons with a test user. Expected result: the user is locked after the configured number of attempts.

## Evidence to keep

M_PASSWORD_POLICY output; lab test record.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-01, PR.AA-03 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(5)(ii)(D), §164.312(d) |
| HHS HPH Cybersecurity Performance Goals | Unique credentials |

## Known side effects

A technical user locked by repeated failed logons, for example after a password change that was not updated in a connection setting, will stop its application. Update stored passwords before changing them in the database.

## Rollback

Unlock the user (ALTER USER <name> RESET CONNECT ATTEMPTS) and correct the stored password.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.2 | First draft |
