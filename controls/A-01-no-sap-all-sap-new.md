# A-01: No SAP_ALL or SAP_NEW on everyday users

| | |
|---|---|
| Control area | A. Roles and authorizations |
| Platform | SAP S/4HANA (ABAP) |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Remove the profiles SAP_ALL and SAP_NEW from every dialog user, service user and system user that is used in normal operation.
- Keep SAP_ALL only on the emergency IDs defined in control C-01. Those IDs stay locked until an emergency is approved.
- Do not assign SAP_NEW in production. It exists to bridge authorization changes during upgrades and should be removed once the upgrade is finished.

## Why it matters

SAP_ALL grants every authorization in the system, including user administration, table changes and debugging. An attacker who takes over a user with SAP_ALL controls the whole system, and an insider with it can change financial or patient-billing data without leaving a business trail. SAP_NEW is often left behind after upgrades and grants broad access that nobody reviews.

## How to test

1. Run report RSUSR002 (transaction SUIM, Users by Complex Selection Criteria) with profile = SAP_ALL. Repeat with profile = SAP_NEW.
2. Run the report in every production client, not only the main one.
3. Expected result: the only users listed are the emergency IDs in the C-01 register, and each of them is locked.

## Evidence to keep

Saved RSUSR002 output for each client, with date and system ID; the current emergency ID register.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-05 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(4)(ii)(B), §164.312(a)(1) |
| HHS HPH Cybersecurity Performance Goals | Separate user and privileged accounts |

## Known side effects

Some technical users (batch jobs, interfaces) were set up with SAP_ALL because nobody built a proper role. Removing it can stop a job. Before removing, run a trace (transaction STAUTHTRACE or ST01) on the job to find the authorizations it really uses, and build a role from that.

## Rollback

Re-assign the profile to the affected technical user for a fixed period while the role is built, and record the exception.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
