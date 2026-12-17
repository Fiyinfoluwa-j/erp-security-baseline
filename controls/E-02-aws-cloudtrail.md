# E-02: AWS: multi-region CloudTrail in a protected bucket, with GuardDuty

| | |
|---|---|
| Control area | E. Logging and monitoring |
| Platform | AWS |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Create a multi-region CloudTrail trail with log file validation enabled.
- Store the logs in an S3 bucket in a separate logging account, or in a bucket with a policy that denies deletion by anyone in the workload account. Block public access on the bucket.
- Enable Amazon GuardDuty in every region in use.

## Why it matters

CloudTrail records who did what in the AWS account. Attackers who gain access often try to switch it off or delete the logs first (playbook P-5). Keeping the logs in a separate place preserves the record even if the workload account is compromised.

## How to test

1. Enable the AWS Config managed rules cloudtrail-enabled, multi-region-cloudtrail-enabled, cloud-trail-log-file-validation-enabled and guardduty-enabled-centralized.
2. From the workload account, try to delete a log object in the log bucket. Expected result: access denied.
3. Expected result overall: all four rules compliant.

## Evidence to keep

AWS Config report; the denied deletion attempt recorded in CloudTrail.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.PS-04, DE.CM-09 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(b), §164.308(a)(1)(ii)(D) |
| HHS HPH Cybersecurity Performance Goals | Centralized log collection |

## Known side effects

GuardDuty and log storage have a monthly cost. Small accounts usually see a modest charge; check the pricing for your region.

## Rollback

Not applicable.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
