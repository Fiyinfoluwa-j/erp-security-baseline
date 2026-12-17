# G-01: AWS: encrypt SAP data and protect backups from deletion

| | |
|---|---|
| Control area | G. AWS account and data protection |
| Platform | AWS |
| Priority | Priority 2 |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Turn on EBS encryption by default in every region in use, and encrypt the volumes and S3 buckets that hold SAP databases, backups and logs with AWS KMS keys.
- Back up the SAP database and file systems with AWS Backup or the database's own backup tool, to a backup vault protected against deletion (AWS Backup Vault Lock or a separate backup account).
- Require instance metadata service version 2 (IMDSv2) on SAP EC2 instances.
- Test a restore at least twice a year.

## Why it matters

Patient billing and supply data held in SAP must be protected at rest. Ransomware groups try to delete backups before they encrypt systems, so a backup that an attacker cannot delete is what makes recovery possible.

## How to test

1. Enable the AWS Config managed rules ec2-ebs-encryption-by-default, encrypted-volumes, ec2-imdsv2-check and backup-plan-min-frequency-and-min-retention-check.
2. Try to delete a recovery point in the locked vault. Expected result: refused.
3. Restore the SAP system to a test instance and record how long it takes.
4. Expected result: rules compliant; deletion refused; restore completed.

## Evidence to keep

AWS Config report; the refused deletion; restore test record with timings.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.DS-01, PR.DS-11, PR.PS-01 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(a)(2)(iv), §164.308(a)(7)(ii)(A) |
| HHS HPH Cybersecurity Performance Goals | Strong encryption, Configuration management |

## Known side effects

Encryption by default applies only to new volumes. Existing unencrypted volumes must be copied to encrypted ones during a maintenance window. Some older tools that read instance metadata need updating for IMDSv2.

## Rollback

IMDSv2 can be set back to optional on a single instance while a tool is updated.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
