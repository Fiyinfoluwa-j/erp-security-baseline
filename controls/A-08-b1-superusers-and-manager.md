# A-08: SAP Business One: limit superusers and secure the default manager user

| | |
|---|---|
| Control area | A. Roles and authorizations |
| Platform | SAP Business One |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.2, not yet lab-tested |

## Setting

- Give the Superuser flag only to named administrators, and keep the number small, ideally two.
- Change the password of the default administrator user created with the company (commonly user code `manager`) and do not use it for daily work.
- Give every other user authorizations through the General Authorizations window, set to Full, Read Only or No Authorization for each function, based on the user's job.
- Set the password policy in Password Administration: minimum length, password change interval and lock after failed logon attempts.
- Lock or remove users who leave, within one business day (see A-04).

## Why it matters

A superuser in Business One can see and change everything, including bank details, payments and user authorizations. In small companies it is common for many users to be superusers because it saves setup time, which removes every internal control the system offers.

## How to test

1. In the Users setup window, list every user with the Superuser flag set.
2. Log on as a non-superuser test user and confirm that functions set to No Authorization are blocked.
3. Check the Password Administration settings.
4. Expected result: only the approved administrators are superusers; restricted functions are blocked; the password settings match the policy.

## Evidence to keep

Screenshot or export of the superuser list; test record; Password Administration settings.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-01, PR.AA-05 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(4)(ii)(B), §164.308(a)(5)(ii)(D), §164.312(a)(1) |
| HHS HPH Cybersecurity Performance Goals | Separate user and privileged accounts, Unique credentials |

## Known side effects

Users who lose superuser rights will find functions they used before are blocked. Build each user's authorizations from their actual tasks before removing the flag, and plan a short period of support afterward.

## Rollback

Restore the specific authorization the user needs. Do not restore the Superuser flag as a shortcut.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.2 | First draft |
