# G-02: SAP HANA: encrypt data, logs and backups, and back up the keys

| | |
|---|---|
| Control area | G. AWS account and data protection |
| Platform | SAP HANA |
| Priority | Priority 2 |
| Status | Draft v0.2, not yet lab-tested |

## Setting

- Turn on data volume encryption, redo log encryption and backup encryption in every database.
- Back up the encryption root keys to a protected location separate from the database backups, and record who can reach them.
- Keep EBS encryption by default on as well (G-01). The two layers protect against different failures: EBS encryption protects the disks, and HANA encryption protects the database files and backups wherever they are copied.

## Why it matters

Database files and backups hold the financial, supplier and patient-billing data in the ERP system. Unencrypted backups copied to another location are a common source of data exposure.

## How to test

1. Run: SELECT * FROM SYS.M_ENCRYPTION_OVERVIEW; in each database.
2. Restore an encrypted backup to the lab using the backed-up root keys.
3. Expected result: data volume, log and backup encryption active; restore succeeds with the saved keys.

## Evidence to keep

Query output; restore test record.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.DS-01, PR.DS-11 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(a)(2)(iv), §164.308(a)(7)(ii)(A) |
| HHS HPH Cybersecurity Performance Goals | Strong encryption |

## Known side effects

If the root keys are lost, encrypted backups cannot be restored. Test the key backup before relying on it. Turning on data volume encryption on a large existing database takes time; plan it for a quiet period.

## Rollback

Encryption can be turned off again, but keep it on; fix key handling instead.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.2 | First draft |
