# A-04: Lock leavers within one business day and review dormant accounts

| | |
|---|---|
| Control area | A. Roles and authorizations |
| Platform | SAP and AWS |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Lock the SAP user and disable the AWS console access and access keys of anyone who leaves, within one business day of the separation date.
- Every 90 days, review SAP dialog users and AWS IAM users with no logon in the last 90 days. Lock or remove them unless an owner confirms the need.
- Set validity end dates on SAP users for contractors and temporary staff.

## Why it matters

Accounts of former staff and unused accounts are a common way in. Nobody notices when they are used, and their passwords are often old or shared.

## How to test

1. Take the HR separation list for the last 90 days. For each person, check the SAP lock status and lock date (report RSUSR200 or SU01) and the AWS IAM credential report.
2. Run RSUSR200 for users with no logon in 90 days, and filter the AWS IAM credential report on password_last_used and access_key_last_used.
3. Expected result: every leaver locked within one business day; every dormant account locked or confirmed by an owner.

## Evidence to keep

The separation list with lock dates; RSUSR200 output; the AWS credential report (CSV) with review notes.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-01, PR.AA-05 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(3)(ii)(C), §164.308(a)(4)(ii)(C) |
| HHS HPH Cybersecurity Performance Goals | Revoke credentials for departing workforce |

## Known side effects

Technical users have no logon dates in the usual sense. Mark them as SAP user type System or Service so the review can filter them out.

## Rollback

Unlock the user after the owner confirms the need, and record who confirmed it.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
